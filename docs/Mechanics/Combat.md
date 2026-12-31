Once combat begins, CardPG becomes a very different game. When combat begins, the group will be given a clear objective to meet for combat to end. Combat will end when the objective has been met, or all enemies are defeated.

### Equipment
Characters carry [Equipment](../Mechanics/Equipment.md) that can aid them in combat. Most equipment can be purchased between adventures, but some can also be found as loot.

### Mechanics
You will have a hand of cards selected from your [Card Pool](../Mechanics/Card%20Pool.md), and each round you will select two of those cards to use that turn. You will choose one of your selected cards to establish your place in the initiative order. Initiative is ascending, from 1-99. On your turn, you can use both cards, in one of three ways:

* Use the ability on the card
* Make a basic attack (2 damage)
* Make a basic move (3 spaces)

Whenever you make an attack, you will roll 4DF and the Luck Die. You will add or subtract your die result from the base value of the attack, which will determine the damage dealt.

If you choose to play a card for an ability that has multiple steps, you must attempt to play each step of the ability, and must do those actions in order.

So, a card that reads "*Move 2, then Attack 2*" is a different card than "Attack 2, then move 2."

Once a card has been used, it goes to your discard pile, unless it has *Expend*.

An *Expend* card used for its card effect goes to your **Expended** zone instead. Using it for a basic move or attack just discards it, which is how you get it back to use as an Expend later. Expended cards return through **Rekindle**, or by spending 1 Fate Point on that card (any time, in or out of combat), and are all returned at Camp and Town. Exile is a separate zone for cards lost to damage, resting and bad luck; Recover returns those.

### Movement

When a card step moves *you*, the game prompts you for it: your cursor becomes a set of footprints, every space you can reach is highlighted on the grid, and clicking one walks your token there. The card then continues to its next step (or ends, if the move was the last one).

A few things worth knowing:

* **Diagonals cost 1 space**, the same as moving straight, so a "Move 3" reaches any space in the 7x7 block around you — corners included.
* **[Freeze](../Mechanics/Keywords.md) subtracts 1 space**, automatically, every time you move. If Freeze would reduce a move to zero, that move is skipped.
* **The highlight is a guide, not a fence.** You can click outside it — you may have equipment or another ability granting extra movement that the game doesn't know about. Your GM is the judge.
* **You can always decline.** Right-click, press Escape, or hit *Skip Move* if you're already where you want to be. You keep the rest of the card — skipping a move never costs you the attack that follows it.
* **A basic move (3 spaces) works exactly the same way.**

When a card lets *an ally* move instead ("one ally within 3 spaces may immediately move up to 3 spaces"), you'll be asked to pick which ally — and then that player moves their own token themselves.

### Armor and Damage
Both characters and enemies have an **armor** value. When an attack deals damage, armor reduces it by its full value — 5 damage against a target with 2 armor deals 3 damage. If damage is reduced to zero or below, no damage is dealt. **Status effects will be triggered, even if an attack value is 0.**

The **Pierce** keyword is spent against Bolster first, and any leftover reduces effective armor. **Bypass** ignores the Shield buff entirely but does not affect armor.

**Bolster**: for the next several attacks against you — one per remaining stack — reduce damage by 1 each. Each time you take a hit, one Bolster stack is consumed (whether or not the attack deals damage). Bolster stacks do not expire at end of round — they last until used up.

**Shield** negates entire attacks. Each incoming attack consumes one Shield stack and deals 0 damage. The **Bypass** keyword ignores Shield (and Bounce) entirely. You can hold at most 2 Shield stacks.

**Direct damage** — a card that says "deal X damage" instead of "attack" — is not an attack: there is no roll and no Luck Die, and it ignores armor, Shield and Bolster entirely.

### Removing and Blocking Effects
Several keywords remove or block conditions and buffs. Each one counts every *different* type once, however many stacks of it there are, and none of them touch ongoing effects unless they say so.

* **Cure** removes conditions only, every stack of each one it picks. **Purge** removes buffs only (all of them). **Stun** removes one ongoing effect, or one buff if there is no ongoing effect.
* **Absorb** and **Renew** remove *both* conditions and buffs, including the target's own helpful ones. Absorb then deals 1 damage per type removed. Renew heals 1 per type removed, and removes Poison first so it never blocks the heal.
* **Immune** blocks the next negative *condition* that would be applied to you, using up one stack. It does not block buffs, or effects such as Muddle and Exhaust. Purge, Absorb and Renew remove Immune like any other buff.

### Special Keyword Rules
* **Fear**: at the start of the next round, the second card you chose is discarded without effect. Your initiative doesn't change. Enemies lose their second action the same way.
* **Disarm**: your next card or ability that includes an attack (a basic attack counts) has its base attack set to 0 and loses all of its keywords. The dice and any bonuses still apply, and steps that aren't attacks still happen.
* **Pin**: your next voluntary move, including a basic move, is reduced to 0 spaces. Being pushed, pulled or coerced isn't affected. Pin lasts until you try to move.
* **Feint**: the next time you are attacked, you gain Shield against that attack, then immediately move 2 and attack for 2 against the attacker — but only if the attacker is adjacent after your move. You keep the Shield either way. An enemy's Feint is hidden from you until it triggers.
* **Bounce**: the next single-target attack against you is redirected to a random nearest enemy — never an ally, the attacker included. Area attacks ignore Bounce.
* **Grudge X**: the attack deals X extra damage if you are below half of your maximum health.
* **Drain**: you heal half (rounded down) of the damage the attack actually deals, after armor and other defences.
* **Swap X**: you swap places with an ally within X spaces. You must be able to see them.
* **Split**: you choose a direction, and the attack hits the two spaces on opposite sides of you (never your own).
* **Fate**: the ability has several possible outcomes. A die is rolled when you play it — a d2 for two outcomes — and only the matching outcome happens.

### Luck Dice
Players and enemies both have a D20 luck die, rolled along with the 4DF. 

**Player Die**

| Roll | Effect |
|------|--------|
| 1 | Card is **exiled** (moves to exile instead of discard) |
| 2 | **Miss** — attack fails |
| 3–17 | No effect |
| 18 | Gain **Fate Point** |
| 19 | Card **returns to hand** (not discarded) |
| 20 | **Critical** — double dealt damage |

**Enemy Die**

| Roll | Effect |
|------|--------|
| 1 | **Miss** — attack fails |
| 2 | Enemy is **Slowed** |
| 3–17 | No effect |
| 18 | Enemy inflicts **Exhaust** (target discards a card) |
| 19 | Enemy inflicts **Muddle** (target exiles a card) |
| 20 | **Critical** — double dealt damage |

If the roller is **Poisoned**, rolls 18–20 have no effect — Poison suppresses positive Luck Die outcomes for both players and enemies.

### Rounds and Turns
At the start of each round, players will select their cards in secret, and enemies will choose an action for the turn. One of these cards will be your lead card, and its initiative value will determine the initiative order (ascending).

If you have fewer than two cards in hand, you must rest instead.

* **Short Rest**: One of your discarded cards is exiled at random, and you recover the rest. You can play your turn as normal.
* **Long Rest**: You recover all discarded cards from your discard pile. Your initiative is set to 99 this turn, and you will not act this round.

If you are **Poisoned**, resting only recovers half of the eligible cards (rounded up) — you choose which.

On your turn, you can use both cards you selected.

Once all combatants have acted, end-of-round keywords will trigger, all timed status effects will tick down, and a new round will begin.

### Ongoing Cards
Some cards have the **Ongoing** keyword. When you play one of these, instead of going to your discard pile it moves to your **ongoing zone**, where it remains active until the effect ends.

Ongoing cards may apply effects at the start or end of each round, react to events like being attacked, or summon creatures that act on your behalf.

You can choose to end one of your own ongoing cards whenever you want, so long as it's not during another player or enemy's action. Send it to your discard pile as normal. An enemy's **Stun** can also end one of your ongoing cards.

Some ongoing cards are tied to an enemy. When you play one, you choose an enemy, and the card keeps acting on that enemy at the start of every round, however far away it goes, until the enemy dies or the effect ends. A card that lasts "for as long as the target is Poisoned" ends as soon as the Poison is gone.

### Exhaustion and Death
Each player and enemy has a health value. Attacks will deal damage to health. If an attack would damage you without reducing your health to 0, you may spend a Fate Point to avoid it entirely: no damage, and none of its effects.

If an attack or direct damage would reduce your health to 0, you must exile a card from your hand or discard pile to negate it instead. Direct damage can't be avoided with a Fate Point. This represents your character becoming tired, and losing access to your full suite of options. If you have no cards left in your hand or discard pile to exile, your character is **killed**.

### Fleeing
Running out of cards is dangerous, but it isn't the same as dying. If, at the start of a round, your hand and discard pile combined have fewer than two cards — nothing to select from, and nothing to rest with — your character **flees** the fight.

- You survive to fight another day.
- You are locked out of future gold and XP rewards until you return to Camp and Town. (Gold and XP you've already earned this adventure are not lost.)

Fleeing and dying are the two ways an adventure can end badly for a character — dying is permanent, fleeing is not.

### Field Rest
Between fights, you get a short time to catch your breath. This happens automatically as soon as the encounter ends:

* All of your discarded, active, and ongoing cards return to hand.
* Your equipment resets
* You lose all buffs and conditions
* You heal 3 health.