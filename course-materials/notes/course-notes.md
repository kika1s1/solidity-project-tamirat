# My Solidity Learning Journal

These are the notes I kept while working through the **Learn Solidity** course on Alchemy University as part of our Blockchain group lab assignment. I tried to write them the way I would actually want to revisit them later: short summaries, the "why", and the small things that bit me while doing the exercises.

> **Course chosen:** Learn Solidity — Alchemy University
> **Assignment weight:** 10%
> **Submission target:** May 6, 2026
> **My role in the group:** complete every exercise, write notes, push code + screenshots to the shared GitHub repo.

---

## 0. The assignment in one paragraph

Register on Alchemy University, set up a shared GitHub repository where every member commits publicly, finish the Learn Solidity course, and push everything we collected along the way — course materials, every exercise's source code, screenshots that prove progress, and tidy folders so the instructor can find things. The Cyfrin Updraft *Smart Contract Development with Solidity* course is allowed as an alternative. We picked Alchemy.

---

## 1. What a smart contract actually is (in my own words)

A smart contract is a program that lives at an address on a blockchain. Once it is deployed, anyone can talk to it — either by *sending a transaction* (which costs gas and may change state) or by making a *read‑only call* (which is free and only returns data).

The piece doing the actual running is the **EVM** (Ethereum Virtual Machine). My Solidity source code is compiled into **EVM opcodes**, and those opcodes are what really get executed.

**Gas, the way I now think of it:**

- Every opcode has a price.
- Cheap opcodes like `ADD` / `MUL` have a small, fixed cost.
- Expensive opcodes like `SSTORE` cost differently depending on what they actually do (writing fresh data, overwriting, or clearing a slot).
- Clearing storage can even refund some gas — the network rewards you for cleaning up.

**TL;DR:** Solidity → EVM bytecode → opcodes → gas. The cost of a transaction is just the sum of the opcodes it ran.

---

## 2. Enums — readable names instead of magic numbers

Before enums, I would have written something like `if (player.movement == 0)` and immediately forgotten what `0` meant. Enums solve that.

```solidity
enum Directions { Up, Left, Down, Right }
Directions move = Directions.Up;
```

**Why I like them now:**

- The compiler stores them as small integers, so they are cheap.
- Reading the code feels like reading English.
- When two contracts share the enum, they share the *meaning* of each value, not just the number.

**Exercise I did:** declared an `enum Foods { ... }` with four foods and saved them into `food1`, `food2`, `food3`, `food4`.

---

## 3. Function overloading — same name, different signatures

Solidity is fine with multiple functions sharing a name as long as their **parameter lists differ**. The compiler picks the right one from the arguments I pass in.

```solidity
function add(uint x, uint y) external pure returns (uint) { return x + y; }
function add(uint x, uint y, uint z) external pure returns (uint) { return x + y + z; }
```

I also learned that a function can return more than one value using a tuple:

```solidity
function double(uint a, uint b) external pure returns (uint, uint) {
    return (a * 2, b * 2);
}
```

**Exercise I did:** wrote an overloaded `double` that takes two `uint` values, doubles each one, and returns them in the original order.

**Gotcha I hit:** overloading works on parameter types, not on return types. I tried to differentiate two functions only by what they returned and the compiler immediately complained.

---

## 4. `selfdestruct` — the contract's self-erase button

The EVM has a `SELFDESTRUCT` opcode. In Solidity it shows up as `selfdestruct(payable target)` and it does two things at once:

1. removes the contract's code from the chain (historically — note that in modern EVM forks the cleanup behaviour has changed, but the pattern in the course still works for learning purposes), and
2. forwards the *entire remaining balance* of the contract to the target address.

```solidity
function donate() external payable {
    selfdestruct(payable(charity));
}
```

**Why the cast?** `selfdestruct` only accepts a **payable** address, so a regular `address` has to be wrapped with `payable(...)`.

**Exercise I did:** rewrote `donate` so that it destroys the contract and sends the full balance to the stored charity address.

---

## 5. Modifiers — reusable guard clauses

A modifier is a small wrapper that runs *around* a function. Inside the modifier, the underscore `_` is the placeholder for "now run the actual function body".

```solidity
modifier onlyOwner() {
    require(msg.sender == owner, "not owner");
    _;
}

function setA(uint x) external onlyOwner { a = x; }
```

I think of modifiers as "stuff before `_`" + "the function body" + "stuff after `_`". That order matters and it explains why a modifier can do *both* pre-checks and post-cleanups.

**Where I use them:** mostly access control. `onlyOwner`, `onlyMember`, `whenNotPaused` — these all share the same shape.

**Exercise I did:** locked `setA`, `setB`, `setC` behind an `onlyOwner` modifier so only the deployer can change them.

---

## 6. Function selectors and the fallback function

Every external function call into a contract starts with a 4-byte **function selector**, which is just the first 4 bytes of the keccak256 hash of the function signature (e.g. `transfer(address,uint256)`).

If the calldata that arrives at the contract does **not** match any selector — because it is random, too short, too long, or simply garbage — Solidity will route the call to the contract's `fallback()` function, *if one exists*.

```solidity
fallback() external {
    lastContact = msg.sender;
}
```

**Exercise I did:** in `Sidekick.makeContact`, I sent calldata to the `Hero` contract that intentionally did not match any of `Hero`'s selectors, which made `Hero`'s fallback fire and update `lastContact`.

**Mental model:** the fallback is the contract's "anything else" handler, like a `default:` branch in a switch statement.

---

## 7. Events — how the outside world watches a contract

Reading every storage slot every block to know what happened on-chain is impractical. **Events** are the official way to broadcast "something interesting just happened" so that frontends, indexers, and backends can subscribe.

```solidity
event Approved(uint256 balance);

function approve() external {
    // ... transfer balance to beneficiary ...
    emit Approved(address(this).balance);
}
```

Events live in the transaction logs, not in storage, which is why they're cheap.

**Exercise I did:** added an `Approved(uint256 balance)` event to the Escrow contract and emitted it from `approve` after sending the funds to the beneficiary.

---

## 8. Structs — grouping related fields

A struct is a custom record type. I used it to bundle together everything I want to store about a single vote.

```solidity
enum Choices { Yes, No, Abstain }

struct Vote {
    Choices choice;
    address voter;
}

Vote[] public votes;
```

**Exercise I did:** the `changeVote` function had to walk the `votes` array, find the existing entry whose `voter == msg.sender`, update its `choice`, and `revert` if the caller had never voted.

**Gotcha:** I had to be careful to revert when no matching vote existed, otherwise the function silently did nothing — which is the worst possible bug because tests pass for the wrong reason.

---

## 9. Dynamic arrays — `push` and `pop`

Storage arrays in Solidity are dynamic. Two operations were enough for the *Stack Club* exercise:

- `arr.push(x)` — append `x` and grow length by 1.
- `arr.pop()` — remove the last element and shrink length by 1.

```solidity
address[] public members;

function addMember(address m) external onlyMember {
    members.push(m);
}

function removeLast() external onlyMember {
    members.pop();
}
```

**Exercise I did:** wrote a Stack Club contract where the deployer is the first member, current members can add a new member, and current members can also `pop` the most recently added one.

**Test I added:** a separate commit with the corresponding tests in `test/StackClub.t.sol`.

---

## 10. Nested mappings — a map inside a map

Mappings can take another mapping as their value type, which is great when the natural lookup is "given key A *and* key B, give me value V".

```solidity
enum ConnectionTypes { Unconnected, Friend, Family, Coworker }

mapping(address => mapping(address => ConnectionTypes)) public connections;
```

Now `connections[alice][bob]` returns the relationship between `alice` and `bob`.

**Exercise I did:** declared the public nested mapping named `connections` exactly as above so the autograder could check `connections[a][b]`.

**Mental model:** treat nested mappings like a 2D table where both axes are dynamic.

---

## 11. Voting contract — executing on-chain governance

This was the most "real" exercise so far. The contract holds proposals; each proposal needs at least **10 yes votes** before it can execute. Once executed, it cannot run again.

The trick was tracking each member's previous vote so that if they *changed* their mind I could correctly decrement the old counter and increment the new one — instead of double-counting.

Pseudo-flow inside `castVote`:

```text
read voter's previous vote
if it existed → decrement that counter
record the new vote
increment the new counter
if yesVotes >= 10 and not yet executed
    mark executed = true
    call(target, data)         // run the proposal
```

**Exercise I did:** updated `castVote` so that once a proposal hits 10 yes votes, the contract calls the target with the proposal payload, and a re-execution guard prevents it from running twice.

---

## 12. Multiple inheritance

Solidity supports multiple inheritance with the `is` keyword:

```solidity
contract Derived is Base1, Base2 { ... }
```

The order in `is Base1, Base2` matters, especially when bases themselves share ancestors — the compiler uses C3 linearization to figure out which `super` call hits which contract.

**Exercise I did:** built a small `Transferable` contract that lets the current owner transfer ownership to a new address, and then made `Collectible` inherit from it so a collectible could be transferred between owners using shared ownership logic instead of duplicating code.

---

## 13. What I will take with me out of the course

- Solidity is small. The hard part is not the syntax, it is **gas-aware thinking** and **trust-aware design**.
- Modifiers + custom errors + events together cover most of the "make this contract safe and observable" work.
- The fallback function and function selectors finally made the EVM feel less mysterious to me.
- Writing tests next to each contract (Foundry-style, in `test/Contract.t.sol`) was the change that actually made me confident in the code I shipped.
- Inheritance is great for sharing intent, but every layer is one more thing to audit, so I now lean toward composition unless inheritance really earns its place.

---

## 14. References I kept open while studying

- Alchemy University — Learn Solidity course
- Solidity language docs (latest stable)
- Ethereum Yellow Paper (skimmed, mostly for opcode + gas intuition)
- Foundry book — for `forge test` patterns
