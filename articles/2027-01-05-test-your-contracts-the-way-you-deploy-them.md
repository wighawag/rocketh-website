---
title: 'Test your contracts the way you deploy them, without a node'
date: 2027-01-05
description: 'rocketh can now run your deploy scripts on a chain inside its own process: no anvil, no port, no Hardhat. What it gives your TypeScript tests, and what it does not do.'
image: /articles/2027-01-05-test-your-contracts-the-way-you-deploy-them.png
---

![Test your contracts without a node, with rocketh](/articles/2027-01-05-test-your-contracts-the-way-you-deploy-them.png)

A contract can pass all its tests and still be deployed wrong. A test often sets up its contracts by itself, with a few lines written for that test, while the real network gets what the deploy scripts do. If a script forgets a step, the tests know nothing about it.

The fix is to have the tests start from the deploy scripts, and rocketh already does that in two cases:

- **With Hardhat**, hardhat-deploy runs your scripts on Hardhat's own in-memory network.
- **With forge, in your Solidity tests.** [`rocketh-forge`](/documentation/foundry/#deployments-in-forge-tests) runs your scripts once and saves the result, and every `forge test` starts from it. Your test gets the deployed contracts by name and typed: `Vault vault = deployer.Vault();`.

What was missing is TypeScript tests without Hardhat: they needed a node running next to them. They do not anymore:

```bash
npx rocketh -e memory
```

This creates a chain inside the rocketh process, runs your deploy scripts on it, and everything is gone when the process ends. There is no anvil to start, no port and no Hardhat. Your TypeScript tests can do the same with one call.

## An example

Here is a game that takes from a vault. The vault only accepts calls from the game, so somebody has to tell it which contract that is.

```solidity
// src/Vault.sol
contract Vault {
    address public immutable owner;
    address public game;
    uint256 public limit = 100;

    constructor(address _owner) {
        owner = _owner;
    }

    function setGame(address _game) external {
        require(msg.sender == owner, "Vault: not the owner");
        game = _game;
    }

    function take(uint256 amount) external {
        require(msg.sender == game, "Vault: not the game");
        _check(amount);
        limit -= amount;
    }

    function _check(uint256 amount) internal view {
        require(amount <= limit, "Vault: too much");
    }
}
```

```solidity
// src/Game.sol
contract Game {
    Vault public immutable vault;

    constructor(Vault _vault) {
        vault = _vault;
    }

    function play(uint256 amount) external {
        vault.take(amount);
    }
}
```

The deploy script deploys both, then connects them:

```typescript
// deploy/001_deploy_game.ts
import {deployScript, artifacts} from '../rocketh/deploy.js';

export default deployScript(
	async (env) => {
		const {deployer, admin} = env.namedAccounts;

		const vault = await env.deploy('Vault', {
			account: deployer,
			artifact: artifacts.Vault,
			args: [admin],
		});
		const game = await env.deploy('Game', {
			account: deployer,
			artifact: artifacts.Game,
			args: [vault.address],
		});

		await env.execute(vault, {account: admin, functionName: 'setGame', args: [game.address]});
	},
	{tags: ['Game']},
);
```

And the test, here with [vitest](https://vitest.dev), starts from that script:

```typescript
// test/Game.test.ts
import {expect, it} from 'vitest';
import type {Game, Vault} from '../generated/artifacts/index.js';
import {loadAndExecuteDeploymentsFromFiles} from '../rocketh/environment.js';

it('takes from the vault', async () => {
	const env = await loadAndExecuteDeploymentsFromFiles({});
	const game = env.get<(typeof Game)['abi']>('Game');
	const vault = env.get<(typeof Vault)['abi']>('Vault');

	await env.execute(game, {account: env.unnamedAccounts[0], functionName: 'play', args: [30n]});

	expect(await env.read(vault, {functionName: 'limit'})).toBe(70n);
});
```

There is no setup in the test. `loadAndExecuteDeploymentsFromFiles({})`, with no provider and no environment, creates the chain and runs the scripts. Each call gets a chain of its own, so tests share nothing.

## Deploy once, for all the tests of a file

A new chain for each test is simple, but every test then pays for the whole deployment. The chain can also take a snapshot and go back to it, so you can deploy once and start each test from there. `createFixtureLoader` does it for you, and gives you the `loadFixture` that Hardhat users know:

```typescript
// test/Game.test.ts
import {createFixtureLoader} from '@rocketh/node/fixtures';
import {createInProcessChain} from '@rocketh/node/in-process-chain';
import {expect, it} from 'vitest';
import type {Game, Vault} from '../generated/artifacts/index.js';
import {loadAndExecuteDeploymentsFromFiles} from '../rocketh/environment.js';

const {provider} = await createInProcessChain();
const loadFixture = createFixtureLoader(provider);

async function deployAll() {
	const env = await loadAndExecuteDeploymentsFromFiles({provider, saveDeployments: false});
	return {
		env,
		player: env.unnamedAccounts[0],
		game: env.get<(typeof Game)['abi']>('Game'),
		vault: env.get<(typeof Vault)['abi']>('Vault'),
	};
}

it('takes from the vault', async () => {
	const {env, player, game, vault} = await loadFixture(deployAll);
	await env.execute(game, {account: player, functionName: 'play', args: [30n]});
	expect(await env.read(vault, {functionName: 'limit'})).toBe(70n);
});

it('starts again from the deployment', async () => {
	const {env, player, game, vault} = await loadFixture(deployAll);
	await env.execute(game, {account: player, functionName: 'play', args: [100n]});
	expect(await env.read(vault, {functionName: 'limit'})).toBe(0n);
});
```

The second test takes all 100, which only works because the 30 of the first one are back in the vault.

On my machine, a file of 50 such tests takes:

| | A new chain for each test | With `loadFixture` |
| --- | --- | --- |
| 2 contracts | 2.8 s | 0.7 s |
| 30 contracts | 4.7 s | 0.8 s |

With a snapshot, the size of the deployment hardly matters anymore.

The tests of a file then share one chain, so they have to run one after the other. That is what vitest does by default, but do not use `it.concurrent` with it. Test files still run in parallel, each with its own chain. [The documentation](/documentation/in-process-chain/#load-fixture) has the details.

## When it fails

Now remove the `setGame` line from the deploy script and run the first version of the test again. rocketh's own lines are left out here:

```
TransactionRevertedError: play on Game reverted with Error("Vault: not the game")
 ❯ Vault.take src/Vault.sol:19:9
 ❯ Game.play src/Game.sol:14:9
 ❯ test/Game.test.ts:10:2
```

This is the mistake that a test with its own setup would not see. The error also says where it happened: the line of the test, then the lines of Solidity it went through.

Put `setGame` back and take 500 instead of 30, and it goes one level deeper, into the internal function:

```
TransactionRevertedError: play on Game reverted with Error("Vault: too much")
 ❯ Vault._check src/Vault.sol:25:9
 ❯ Vault.take src/Vault.sol:20:9
 ❯ Game.play src/Game.sol:14:9
 ❯ test/Game.test.ts:10:2
```

You get this when the project is compiled with forge and [`@rocketh/forge`](/documentation/foundry/) is installed. The names of internal functions also need `ast = true` in `foundry.toml`.

We were careful with these lines, because a wrong line is worse than no line: you would go and look for the bug in the wrong place. So a contract whose source changed since the last build gets no line. With the optimizer or `via_ir`, the compiler merges and moves code, so each line says `approximately`. And when rocketh cannot tell why a mined transaction failed, it says that instead of guessing.

`console.log` works too, from `hardhat/console.sol` or `forge-std/console.sol`, and prints as it does under Hardhat.

## What is inside

The chain is [webevm](https://github.com/wighawag/webevm), a small Ethereum node written to run inside a web page. I made it so that games could be played offline, with their real contracts, in a browser tab. The [playground](https://play.rocketh.dev) uses it as well.

A chain that fits in a page also fits in a test. In Node, webevm runs here on evm2 compiled to WebAssembly, which npm installs like any other package, with no native binary.

We looked at two other ways. Starting anvil in the background works, but it is still a node on a port, and a binary to install. EDR, the engine of Hardhat, can fork, but it is a native binary made for Hardhat's needs, and it cannot give its state back. webevm can, so the state your scripts leave can be loaded in a `forge test` with `vm.loadAllocs`.

## Does it hold on a real project?

I tried it on [jolly-roger](https://github.com/wighawag/jolly-roger), my template for onchain apps, on a copy where Hardhat was removed completely. It passed all of its 25 contract tests. Its 86 end-to-end tests passed too, with the same chain served on a port for the browser.

## What it does not do

It does not fork. To rehearse an upgrade against a live network, use anvil or Hardhat: [Rehearse on a fork](/documentation/fork-runs/).

It is also a small node, so it does not answer everything anvil and Hardhat do. That list gets shorter with each release, so I keep it in the documentation and not here: [What differs from anvil](/documentation/in-process-chain/#what-differs-from-anvil) is always the current one.

## What comes next

I am working on something I am quite excited about: a Solidity debugger that runs in the page, next to your app. A transaction fails, and you step through its source and look at its variables, right there. It will get its own article when it is released.

## Try it

In a project that already uses rocketh:

```bash
pnpm add -D webevm @webevm/devnode evm2-wasm
npx rocketh -e memory
```

For the Solidity lines you need rocketh 0.37 or later. If you start from nothing, [Get started without Hardhat](/documentation/getting-started/) sets up a project with forge, and [Run and test without a node](/documentation/in-process-chain/) is the full page on this.

If something does not work in your project, please [open an issue](https://github.com/wighawag/rocketh/issues). The methods your tests need and that are missing here are what I would most like to hear about.
