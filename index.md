---
layout: default
title: How are design tools made in digital card games?
---

*A thesis journey through building a card designer in Unreal Engine 5.*
*Gustav Engelbrektsson · Game Programming, YRGO · Autumn 2026*

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">
  <img src="assets/images/game-title.png"
       alt="Card Caboose title image"
       style="width: 90%; height: auto; object-fit: contain;">
</div>

* Table of contents
{:toc}

---

## Introduction

Welcome! My name is Gustav Engelbrektsson. For the last two months I've been exploring, and building, the kind of design tools that live behind the scenes of digital card games. Mostly I wanted to know what tools developers build for themselves to work faster without the quality, or their patience, falling apart.

This topic is a bit personal. I love optimising things in my life, and I love strategy games. Both come down to the same thing: how well you use the resources you have. A card game is basically a pile of small resources (the cards), and every card that bends the rules is a little puzzle someone has to build.

What I really wanted to dig into was card games specifically, because I had a hard time believing that the industry standard is writing every card by hand in code. Even a library of hand-written behaviours sounded tiring and hard to maintain at scale. The mere idea of manually updating a deck of 60 cards feels illegal and punishable, even in a small project.

So I set myself two goals. The first was to research how we can save time when developing card games. The second was to build an environment where I could test how such tools actually hold up over time, not just in a demo.

That environment is **Card Caboose**, the multiplayer card game my team is making in Unreal Engine 5. It's in the same family as the Swedish game *Skitgubbe*: you play cards onto a shared pile and have to beat its value, four of the same value burns the pile, and you can steal cards from each other. The first player out of cards wins the round. My teammate Magnus built most of the game loop and networking. My part was the card system, and the tool designers use to make cards.

Who is this for? Programmers about to build their first editor tool, designers who want to know how a card becomes data, and anyone who's ever wondered why "just add one more card" is never *just* one more card. I'll show the patterns I used with diagrams, real code from the project, and the days things went wrong. A few of those days had tears in them.

---

## Research Question

> **"How are design tools made in digital card games?"**

It's a broad question on purpose. There are tons of tools you could build for game development in general. Any task that is repetitive or tedious can justify a tool. So I narrowed it to the problem every card game has: **how do you produce lots of assets of the same type, each with its own logic, and edit many of them at once, without a programmer being involved in every single card?**

Are there tools out there with established rules? Are there paths that are proven bad? To get somewhere concrete I split the main question into four smaller ones:

1. **Architecture:** what does the game's code need to look like so that designers can create card behaviour without writing code?
2. **Responsibility:** where does the line go between what a programmer builds and what a designer authors?
3. **Trust:** how does the tool stay reliable in a networked game where the server has the final say?
4. **Testing:** besides the editor itself, what does a designer need to see that a card actually works?

**Why it matters.** Answering this is useful well beyond card games. Any game with lots of similar-but-different content (items, abilities, enemies, upgrades) runs into the same wall: the content grows faster than the programmers. Learning how to hand that content over to designers safely means fewer bottlenecks, faster iteration, and programmers who get to spend their time on the hard problems instead of on "can you make this card draw two instead of one?"

**Scope.** I focus on card behaviour and the game rules it touches. The in-game shop and items share the same system, but they're only covered where they overlap. Art, audio and card visuals are left out.

---

## Research

### Week 1: starting with a hunch

Day one was a lecture, a fresh logbook, an empty Miro board and a lot of YouTube. Very early I found a video about using the **Decorator pattern** for a card game (git-amend's *"How to use the Decorator Pattern (Card Game Example)"*). It seemed like a good line of thought. I also wrote "Adapter/Wrapper pattern, is this relevant?" in my notes, which tells you how sure I was.

By day two I had something running. I created a `UCardDataAsset` class in C++ with the `BlueprintType` and `Blueprintable` specifiers, so that it showed up inside the Unreal editor after building in Visual Studio. I had to fight Unreal and Visual Studio for a while before they agreed to work together again. We'll see how long that friendship lasts.

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">

  <img src="assets/images/day02-first-data-asset.png"
       alt="Code example for first data asset"
       style="width: 50%; height: auto; object-fit: contain;">

  <img src="assets/images/day02-first-data-asset-visualized.png"
       alt="The first Card Designer window in the Unreal editor"
       style="width: 50%; height: auto; object-fit: contain;">

</div>

*Figure 1. Day two: the first `UCardDataAsset` in C++ (left) and how it showed up in the editor (right).*

The result made me feel incredibly confident about just going for it, and *that* was the red flag. What had I missed? What alternatives were left? My supervisor Mike agreed that the path probably was right, but that I should know *why* it was right by properly ruling out the others. So that's what the next week was for.

### What does the industry actually do?

The first surprise was that most common "card tools" aren't engine tools at all. Many designers prototype outside the engine with tools like **nanDECK**, **Component Studio**, **Squib**, **Card Maker**, or just Photoshop and GIMP. They lay out cards, print them, and playtest with friends. Those tools are great at templates for title, image, cost, frame and colour theme, but they don't help anyone inside of game engines nor does it answer any practical questions that I have that's for active development.

Tools inside a developer environment seemed simpler in form and tailor-made for each game. Most of them are in-house and rarely shared. What I found from Unreal's own talks and channels was mostly general advice and surface-level Blueprint features. What I could take from those videos was how to *structure and present* a tool in Unreal's Editor Utility Widgets. My case was different from the layout tools anyway. I didn't need to make cards look right. I needed to make new cards with unique functions whenever we wanted.

The most useful written source was Matthias Steinboeck's thesis *Game Design Patterns in Digital Card Games* (2017), which made me think about cards as combinations of recurring mechanics rather than one-offs. On the engine side, Epic's documentation on the Details panel and on creating new asset types in C++ showed how far you can get with Unreal's built-in editors. Epic's course on pipeline automation drove home the basic idea of tooling: if a task repeats, automate it.

### Five candidates

By week 2 I had listed the approaches I felt "locked into":

| Candidate | The idea in one line |
|---|---|
| **Data-driven** | Store card settings in Unreal Data Assets and refer to cards by ID. |
| **Composition / effect lists** | Every card runs the same logic, but each has a different list: "Draw", "Discard", "Change value"... |
| **Decorator / wrapper** | Wrap a card in layers that each add a tweak: free to play, draw one more, a new target. |
| **Strategy** | Interchangeable rule objects that answer questions for the card. |
| **Event-driven** | Cards listen for events like `OnTurnStarted` or `OnPileReset` and react. |

To judge them I wrote down the pressures the system was under:

| Pressure | What it meant for us |
|---|---|
| **Variety** | Any card should be able to do different things, in any order ("draw 2, discard 1, draw 1"). |
| **Authoring** | Non-programmers must be able to build cards with the tool, without code. |
| **Growth** | New behaviours must be addable without rewriting old ones, or old cards. |
| **Per-copy state** | Two 5 of Hearts can differ in a match (one being upgraded or modified). |
| **Networking** | Four machines must agree on what happened, with small and trustworthy messages. |
| **Shipping** | Editor tooling must never end up in the packaged game. It only serves as an editor tool. |

On the tenth day I had gotten to a conclusion, the focus would be a data-driven structure, leaning on the Strategy pattern. In my own journal I wrote "I THINK" in capitals, because at some point you can only speculate for so long before you need practical examples. Spoiler: it ended up as a *mix* of patterns, and one of them wasn't Strategy at all.

### "Data-driven" is a scale, not a yes/no

![The data-driven scale from hard-coded to scripted, with Card Caboose at level 2](assets/diagrams/02-data-driven-spectrum.svg)

*Figure 2. The data-driven scale, from rules in code to rules in data.*

This picture was the first thing that made the choice feel solid. At **level 1** (just numbers in a table) you can't express "always playable". At **level 3** (a scripting language inside each card) you're suddenly building an interpreter, a debugger and an editor, and designers can script infinite loops. **Level 2** is the sweet spot. Programmers build small, tested blocks, and designers pick and order them.

> **In plain words:** the designer doesn't write the rules. They *combine* rules that a programmer already wrote and tested, like building with LEGO instead of moulding your own plastic.

### Composition beats inheritance

The "obvious" object-oriented way to make cards is a class per card: `BP_Card_Two`, `BP_Card_Five`, `BP_Card_Ten`... It falls apart the moment you want a Ten *with* any additional effects.

![Inheritance tree with a duplicated class next to cards built as lists of passives and effects](assets/diagrams/03-inheritance-vs-composition.svg)

*Figure 3. One class per card (left) versus cards built as lists of passives and effects (right).*

With inheritance, every new *combination* needs a new class, and shared logic gets copied between siblings. Programmers call this a **class explosion**. With composition, the number of classes grows with the number of *behaviours*, not the number of combinations. A card is just a different list.

An important thing I learned here: I didn't throw away object-oriented programming, I **moved the polymorphism one level down**. The card itself isn't polymorphic. Its *parts* are. Inheritance and virtual functions are still there, inside the passive and effect classes.

### One template, many copies

![A single card data asset shared by several lightweight card copies, with only IDs sent over the network](assets/diagrams/04-template-and-copies.svg)

*Figure 4. One shared template, many light copies, and only IDs on the network.*

A `UCardDataAsset` describes what a Hearts Ten *is*. This is the **Type Object** pattern: the "type" of a card is data, not a class. The copies moving around in a match are tiny `FNetworkedCard` structs holding a `CardID`, a unique instance ID, an owner and the current value. That's the **Flyweight** pattern: share the heavy, unchanging part and keep the per-copy part small.

It pays off three times. Designers make new cards by making data. Changing the asset changes every copy. And the network only has to send a number like `1009`, because every machine already has the templates on disk. During the second week we reserved a whole range of IDs for exactly that reason ("Hearts 1" is 1001, "Hearts 2" is 1002, "Hearts 3" is 1003, and so on).

The cost is discipline. If someone stores "times played" inside the shared template, every copy shares that counter. So the rule became: **templates never hold per-copy state.**

### Passives are strategies: the game asks, the card answers

![The rules library asks a question and several passives answer, one yes is enough](assets/diagrams/05-strategy-passives.svg)

*Figure 5. The Strategy pattern in general (top) and as passives in Card Caboose (bottom).*

Some card abilities don't *do* anything. They change how a rule answers. "This card can always be played." "The pile sees through this card." "Play again after this one." Those are **passives**, and they're the Strategy pattern: a family of interchangeable answers behind one common set of questions.

```cpp
/** Base class for all card passives. */
UCLASS(Abstract, Blueprintable, EditInlineNew, DefaultToInstanced, CollapseCategories)
class UCardPassive : public UObject
{
    /** Return true to let this card be played regardless of the value to beat. */
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Passive")
    bool BypassesValueCheck(const FCardPlayContext& Context) const;

    /** Return true to burn the pile when this card lands on top. */
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Passive")
    bool BurnsPile() const;

    // ...IsTransparent, GrantsExtraPlay, ModifyDisplayValue, ModifyDisplayTexture
};

/** This card can be played regardless of the current pile value. */
UCLASS(meta = (DisplayName = "Always Playable"))
class UPassive_AlwaysPlayable : public UCardPassive
{
    virtual bool BypassesValueCheck_Implementation(const FCardPlayContext& Context) const override;
};
```

Each passive only overrides the questions it cares about. Everything else returns a neutral default, so the game can ask every passive every question without checking which ones are "relevant". The calling code never says "if this is a 5", which means it **doesn't need to change** when someone adds a new passive. That's the Open/Closed Principle: open for extension, closed for modification.

Two small Unreal details do a lot of work here. `EditInlineNew` and `DefaultToInstanced` let a designer pick a passive from a dropdown and edit its settings right inside the card. `BlueprintNativeEvent` means a technical designer can even make a new passive in Blueprint, and it shows up in the same dropdown.

### Effects are commands: actions you can line up

This is where my "I THINK" came back to bite me. I'd been calling the whole effect system "the Strategy pattern". The Unreal documentation assistant I used for research summaries corrected me: **passives are Strategies, but effects are Commands.** A strategy *answers a question*. A command *performs an action*.

![Command pattern in general, and a card's On Played list of effect objects](assets/diagrams/06-command-effects.svg)

*Figure 6. The Command pattern in general (top) and as a card's On Played list (bottom).*

A Command is an action turned into an object. It holds everything the action needs, including its settings, and exposes a single `Execute`. Here's a real one from the project:

```cpp
ECardEffectResult UEffect_DrawCards::Execute_Implementation(const FCardEffectContext& Context)
{
    ACardPlayerState* PS = ResolveSubject(Context, Subject);
    if (Context.TurnManager && PS)
    {
        Context.TurnManager->DrawExtraCards(PS, AmountToDraw);
    }
    return ECardEffectResult::Completed;
}
```

Because actions are objects, they can be **stored, ordered, repeated and inspected**. "Draw 2, then discard 1, then draw 1" is just three objects in an array. A card has one list per trigger (**On Played**, **On Drawn** and **On Stolen**), and the order in the list is the order they run in. Later the same property let me put effects in a queue, which turned out to be the most important part of the whole system.

| | Strategy (passive) | Command (effect) |
|---|---|---|
| Purpose | Answers a question | Performs an action |
| When it runs | Whenever the game asks | When a trigger fires |
| Returns | A value (yes/no, a number) | "Done" or "waiting for the player" |

### So what happened to the Decorator?

The video that started it all deserves an answer. A Decorator wraps an object in another object with the same interface, layer upon layer, like an onion.

![Nested decorator layers next to a flat list of passives](assets/diagrams/07-decorator-vs-list.svg)

*Figure 7. Decorator layers (left) versus the flat passive list I built (right).*

It's powerful, but in an editor it's painful. Every layer has to forward every call it doesn't change. Removing the middle layer means re-wiring the nesting. And the order is hidden in how deep something sits. A flat list gives designers the same "layered modification" with one click to add, remove or reorder. The Decorator *idea* lives on: each passive can tweak what the previous one decided. The *structure* didn't make it.

### Why not events everywhere?

An event bus ("whenever any card is drawn, react") is great for reactive cards. But Unreal's documentation is clear that the order in which functions bound to a multicast delegate run is not guaranteed, and card games live and die by resolution order. Events also can't *answer* questions, and every listener has to be cleaned up when a card leaves play. So I kept the event *names* (On Played, On Drawn, On Stolen), but the game calls them **explicitly, at known points, on the server**. It's event-driven in vocabulary and explicit in execution.

I also looked at Unreal's **Gameplay Ability System**. It's powerful and battle-tested, but it's built around actors with attributes and abilities. A turn-based game with a pile value doesn't map onto it cleanly, and it wouldn't solve the core need, ordered lists of behaviours a designer can edit, any better.

### The verdict

Each candidate rated against what the tool needed: **Good**, **Partly** or **Poor**.

| Requirement | Class per card | Flags + switch | Decorator chain | Event bus | **Passive + effect lists** |
|---|---|---|---|---|---|
| Designers build cards without code | Poor | Partly | Partly | Partly | **Good** |
| Combine behaviours freely | Poor | Partly | Good | Good | **Good** |
| Explicit, visible order | Partly | Partly | Poor | Poor | **Good** |
| Can answer questions | Good | Good | Good | Poor | **Good** |
| Add behaviours without touching old code | Partly | Poor | Good | Good | **Good** |
| Easy to edit in the Details panel | Poor | Good | Poor | Partly | **Good** |
| Easy to debug | Good | Good | Partly | Poor | **Partly** |

The "Partly" on debugging is an honest cost. When behaviour is spread over many small classes, "where does this card's behaviour come from?" takes one more step to answer. The tool and good tooltips are how I pay for that.

---

## Knowledge Transfer

This is the process part: how the building blocks came together, and what each week taught me.

![Project timeline from week 1 to week 7](assets/diagrams/12-project-timeline.svg)

*Figure 8. The seven project weeks, based on my daily logbook.*

### Week 3: building the Card Designer

With the patterns settled, the tool could grow up. The **Card Designer** is an Editor Utility Widget (`EUW_CardDesigner`) on top of a small C++ editor library. That library is a **Facade**: the widget calls simple functions like "save working card", and the library deals with Unreal's AssetTools, Asset Registry, package saving and dialogs behind the scenes.

By the end of the week the tool could create, save, edit and load cards, and keep a **registry** of every card ID up to date. A few features ended up mattering more than I expected:

- **ID status lights.** Green means the ID is free. Yellow means it's taken, and saving will ask how to resolve it. Red means it's invalid, and the next free ID is picked on save. A tiny feature that prevents a whole class of bugs.
- **A working copy.** You edit a *draft*, and nothing touches disk until you press Save. That gives you Revert, "Save as New" and "Load as Template" (clone a card and start from there) almost for free.
- **Resave All Cards.** When a class or property is renamed, every card asset can be updated in one go instead of by hand. Mass editing was literally one of my research goals.
- **A registry grid.** Every card as a thumbnail with its ID, so you never have to leave the tool to find one.

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">

  <img src="assets/images/id-implematation-available-lamp.png"
       alt="Green ID lamp: the ID is available"
       style="width: 30%; height: auto; object-fit: contain;">

  <img src="assets/images/id-implematation-invalid-lamp.png"
       alt="Red ID lamp: the ID is invalid"
       style="width: 30%; height: auto; object-fit: contain;">

  <img src="assets/images/id-implematation-unavailable-lamp.png"
       alt="Yellow ID lamp: the ID is taken"
       style="width: 30%; height: auto; object-fit: contain;">
</div>

*Figure 9. The ID status lamps: available, invalid and taken.*

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">

  <img src="assets/gifs/toolrecordingsmall.gif"
       alt="An early version of the Card Designer in use"
       style="width: 80%; height: auto; object-fit: contain;">
</div>

*Figure 10. An early version of the Card Designer in action.*

One rule I made early and never broke: **the `DATA` folder is holy.** The tool only works inside `Game/DATA` and `Game/DATA/Cards`. If something there is moved or renamed by hand, the tool stops working. I kept the editor code in its own module too, so editor tooling can never leak into the shipped game. The game module doesn't even know the tool exists.

### Week 4: content, and the Saturday that went wrong

I used my own tool to create all the cards the base game needed. That was the first real test of whether the tool was worth it. Then I set up three starter decks as Data Tables (`DT_DeckPoker`, `DT_DeckTrimmed`, `DT_DeckHalf`), each row being "which card asset, how many". Data Tables are perfect for that kind of flat, spreadsheet-like data. They're bad for cards themselves, because a table row can't comfortably hold a list of polymorphic effect objects.

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">
  <img src="assets/images/datatable-example-variants.png"
       alt="The three deck Data Table assets"
       style="width: 30%; height: auto; object-fit: contain;">
</div>

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">

  <img src="assets/images/datatable-example-inside.png"
       alt="The rows inside a deck Data Table"
       style="width: 60%; height: auto; object-fit: contain;">
</div>

*Figure 11. The three starter decks as Data Tables, and the rows inside one of them.*

Then came Saturday. I spent half the day trying to wire everything into Magnus's game loop at once. I drowned in my code and theirs, everything broke, and there were a few tears. After debugging for a while I reverted the whole project to Friday's version.

**Lesson:** integrate in small steps, and review before implementing. From then on every change was planned, reviewed and tested one step at a time. That rule shaped the rest of the project more than any pattern did.

### Week 5: the day the cards took over

On Monday I started over, read through all the code again, and on **Tuesday, November 10th** it worked. The game now listened to the passives on the cards. We separated all logic from the hard-coding, so the gameplay events became functions that get called based on the list of objects on each card.

![Before and after: a switch on card rank in code versus a Hearts Ten that carries its own passives](assets/diagrams/01-rules-in-code-vs-data.svg)

*Figure 12. Before: the code knew the special ranks. After: the card carries its own rules.*

The Hearts Ten, for example, now simply has **Always Playable**, **Burns Pile** and **Play Again** on it, and the game reads and runs them. Soon after, we deleted the old hard-coded rules completely. That felt scary, and it was the most important step of all. As long as the old code existed, the tool was a suggestion. Without it, **the tool is the only way to make a card special.**

The next problem was order. What happens when you draw two cards that both have On Drawn effects, while another effect is still running? So I built what my logbook calls the "queue master":

![The effect queue runs effects one at a time, can pause for a player choice, and stops after 200 effects](assets/diagrams/08-effect-queue.svg)

*Figure 13. The effect queue: one effect at a time, with a pause for player choices.*

```cpp
while (Pending.Num() > 0)
{
    if (ExecutedThisResolution >= MaxEffectsPerResolution)
    {
        // Two cards that keep triggering each other: stop instead of freezing the server
        Pending.Reset();
        break;
    }

    const FQueuedCardEffect Entry = Pending[0];
    Pending.RemoveAt(0);
    ++ExecutedThisResolution;

    if (Entry.Effect->Execute(Entry.Context) == ECardEffectResult::WaitingForInput)
    {
        bWaitingForInput = true;   // Resume() continues from here once the player has chosen
        return;
    }
}
```

The queue runs effects first-in-first-out, one at a time, on the server. An effect that needs a decision, like "which card do you discard?", returns *WaitingForInput*. The queue pauses, the player gets 15 seconds to choose (or the server picks at random), and then it resumes. Collectible card games call this kind of thing a resolution stack. Because the effects were already Commands, adding it was an evolution, not a rewrite.

> **In plain words:** the queue is a to-do list for card effects. It does one thing at a time, can wait for you to make a choice, and gives up if the list never ends.

### Week 6: rules, rules, rules

With the core in place, the rest of the game's rules went in one reviewed step at a time:

1. On Drawn and On Stolen triggers, with the loop guard.
2. Passing the turn (only after playing) and refilling the hand.
3. Follow-up plays, **interjections** (playing out of turn) and a 10-second priority window for whoever interjected.
4. Mixed multi-card plays: stacks and ladders.
5. Extra plays from four of a kind or Play Again.
6. Player choices and the new effects that need them (Discard, Sneak In, Reverse Pile...).

Here's how it all fits together:

![Architecture: design-time tool and assets on top, runtime database, turn manager, rules library, queue and state below](assets/diagrams/11-architecture.svg)

*Figure 14. The architecture: the design-time tool on top, the runtime systems below.*

The piece I'm happiest with is the **rules library** (`UCardRulesLibrary`). Every "may this happen?" question goes through it: can this be played, can I pass, can I pick up the pile, is this a forbidden last card? The server uses it to accept or reject requests, and the clients use *the same functions* to highlight playable cards. When a move is rejected, the library also returns a readable reason, which the HUD shows to the player.

![Client asks, server validates and runs effects, state is replicated to every client](assets/diagrams/09-server-authority.svg)

*Figure 15. Clients ask, the server decides, and every client sees the result.*

The game is **server-authoritative**. Clients only send *intent* ("I want to play instance 17"), and the server decides. That gives us three things for the price of one: four machines can't disagree, a modified client can't play an illegal card, and the server decides who gets to see what (your hand stays hidden).

And this is the whole life of a single play:

![One play from drag to next turn, in five steps](assets/diagrams/10-a-play-step-by-step.svg)

*Figure 16. One play, from dragging a card to the next turn.*

Even the "you can't end on a special card" rule is defined through data. A special card is simply one that has passives. Designers decide what counts as special without needing to know that the rule exists.

### Week 7: the debug menu and the burn that wouldn't burn

To test a card you used to have to play until it showed up, which is slow and random. So I built an in-game **debug menu** (open it with `DebugMenu` in the console). It can give cards, set your hand, set the pile, trigger a card's effects directly, give items and gold, take over the turn and skip to the next phase. A designer can set up an exact situation in seconds. It's compiled out of shipping builds.

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">
  <img src="assets/images/debugmenu-ingame.png"
       alt="The debug menu open in-game"
       style="width: 60%; height: auto; object-fit: contain;">
</div>

*Figure 17. The in-game debug menu.*

During playtests one bug drove me up the wall: playing 3, 4, 4, 4, 4 didn't burn the pile, even though four of a kind should. I added logging to the server and found that the play never reached it at all. It was a Blueprint/merge issue, not the rules. After that was sorted out it just... worked.

**Lesson:** when the rules are data, a bug can live in the code, in the data, or in the Blueprint wiring between them. Logging beats guessing every time.

### Working with AI assistants

I want to be open about this, because it's part of how the tool got made. I used Unreal Engine's documentation assistant to research and summarise patterns and alternatives. That's where the "effects are Commands" correction came from. For the C++ implementation, code reviews and clean-ups I worked together with Claude, an AI coding assistant. My workflow was always the same, I seek a deeper understanding and use the tools to proofread and teach me new things. I then iterate changes and use the assistant for code reviewing and teaching. The assistants made me faster in understanding coding and brainstorming.

### How to add a new effect (the recipe)

This is the knowledge transfer in its most literal form. If you join the project tomorrow and want a card that, say, gives every player one gold:

1. Create a class that inherits from `UCardEffect`. Give it a `DisplayName`, which is what designers see in the dropdown.
2. Add its settings as `UPROPERTY(EditAnywhere)` fields. They appear in the Details panel automatically, and the comment above each one becomes its tooltip.
3. Override `Execute_Implementation`. Read what you need from the context, change the game *only* through the turn manager, and return `Completed`, or `WaitingForInput` if the player needs to choose.
4. Never store per-match data on the effect itself, because it's shared by every copy of the card.
5. Build. The effect is now in the dropdown of every card, under every trigger.

```cpp
/** Every player gains gold. */
UCLASS(meta = (DisplayName = "Gold For Everyone"))
class UEffect_GoldForEveryone : public UCardEffect
{
    GENERATED_BODY()
public:
    /** Gold each player receives. */
    UPROPERTY(EditAnywhere, Category = "Effect")
    int32 Amount = 1;

    virtual ECardEffectResult Execute_Implementation(const FCardEffectContext& Context) override;
};
```

That's it. No changes to the turn manager, the rules library or any existing card. Once a programmer writes the *verb*, designers can write as many *sentences* with it as they like.

---

## Presentation

Here's what the finished system gives a designer:

| Building block | What's available today |
|---|---|
| **Triggers** | On Played, On Drawn, On Stolen |
| **Effects** | Draw Cards, Steal Cards, Discard Cards, Reload, Reverse Pile, Sneak In, Take From Garbage, Hide In Deck, Gain Wealth (and Explode, still a placeholder) |
| **Card passives** | Always Playable, Transparent, Play Again, Burns Pile, Camouflage |
| **Item passives** | Extra Hand Size (the Glove), Interject On Any Turn (the Water Gun) |
| **Tool features** | Create, edit, save, revert, save as new, load as template, ID lights, registry grid, resave all |
| **Testing** | In-game debug menu, rejection reasons in the HUD |

### Making a card, start to finish

1. Open the Card Designer and press **New Card**. The ID light turns green.
2. Set the name, value and texture.
3. Under **Passives**, add **Always Playable**.
4. Under **On Played**, add **Reverse Pile**.
5. Save, start a match, open the debug menu and give yourself the card.

Play it as a 6 onto a pile of 2, 3, 4 and 5, and the pile flips into 6, 5, 4, 3, 2. Then the *new* top card's On Played effects run. The designer never scripted that chain. It falls out of two simple blocks working together, and that's the whole point of the system.

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">
  <img src="assets/gifs/ToolExampleCreation.gif"
       alt="Creating the example card in the Card Designer"
       style="width: 80%; height: auto; object-fit: contain;">
</div>

*Figure 18. Creating the example card above in the Card Designer.*

<div style="display: flex; flex-wrap: nowrap; gap: 20px; align-items: flex-start;">
  <img src="assets/images/the-final-tool-look.png"
       alt="The finished Card Designer"
       style="width: 80%; height: auto; object-fit: contain;">
</div>

*Figure 19. The finished Card Designer.*

---

## Reflection

So, **how are design tools made in digital card games?** My answer, after building one: **from the inside out.** The Card Designer widget is maybe a fifth of the work. Most of it went into making the game *ask* the data instead of *knowing* the answers:

- moving every rule question into one library,
- turning card behaviour into passives and effects,
- building a queue that can run those safely on a server,
- and deleting the old hard-coded rules so the tool became the *only* way.

Once the architecture accepts data, the tool on top is thin.

**On my sub-questions:**

1. **Architecture:** a data-driven structure at "level 2". Cards are templates, behaviours are small objects, passives are Strategies and effects are Commands, all composed in lists.
2. **Responsibility:** programmers write the verbs (effect and passive classes), and designers write the sentences (cards).
3. **Trust:** server authority, small IDs on the wire, and one rules library that every machine runs.
4. **Testing:** the editor wasn't enough on its own. The debug menu and the rejection reasons are what made the tool *usable*, because a designer needs to see a card work, not just describe it.

**Trade-offs I chose, and what they cost:**

- **The top card decides.** In a multi-card play only the top card's passives and effects count. It's easy to predict and to explain, but it limits some combinations.
- **List order is execution order.** Very readable, but there's no priority system for complicated interactions.
- **A hard cap of 200 effects.** A runaway loop becomes a bug report instead of a frozen server, but a legitimately huge combo would get cut off.
- **Indirection.** Behaviour spread over many small classes is harder to step through in a debugger than one big switch.

**What I would do differently:**

- **Plan the vocabulary with designers first.** The architecture held up. The names didn't always. The *Subject* and *Target* settings on effects confuse people, and the effect dropdown isn't filtered yet: item-only effects show up on cards, and every effect is offered under every trigger. That's where designers get stuck, not in the code.
- **Integrate smaller and earlier.** My Saturday disaster happened because I tried to merge a whole week at once.
- **Write automated tests for the rules library.** It's the perfect candidate: pure functions with clear answers. Manual playtests found the bugs, but slowly.

**Where it goes next:** the shop and its items (card packs, a deck service, player colours on card backs, stamps) are planned for after the thesis period. Further out, there's room for "whenever X happens" cards, done as trigger entries the server runs in a fixed order rather than as raw events. There's also room for warnings in the tool when two passives clash.

Looking back at my old note, *"Decorator pattern, seems like a good line of thought"*: it wasn't wrong, just not the answer. The research taught me that design tools aren't one pattern. They're a few small, boring, well-chosen patterns that let other people be creative safely. Updating 60 cards by hand still feels illegal. Now I don't have to.

Life is pretty good.

---

## Sources

**Unreal Engine documentation and learning**
- Epic Games. *Details Panel Quickstart Guide for Unreal Engine (5.7).* <https://dev.epicgames.com/documentation/unreal-engine/details-panel-quickstart-guide-for-unreal-engine?application_version=5.7>
- Epic Games. *Unreal Engine: How to create new assets in C++.* <https://dev.epicgames.com/community/learning/knowledge-base/wzdm/unreal-engine-how-to-create-new-assets-in-c>
- Epic Games. *Technical Guide to Linear Content Creation: Pipeline Development – Pipeline Automation.* <https://dev.epicgames.com/community/learning/courses/qEl/unreal-engine-technical-guide-to-linear-content-creation-pipeline-development/YD5r/unreal-engine-pipeline-automation>
- Epic Games. *Blueprint Editor Cheat Sheet in Unreal Engine (5.6).* <https://dev.epicgames.com/documentation/unreal-engine/blueprint-editor-cheat-sheet-in-unreal-engine?application_version=5.6>
- Epic Games. *Multicast Delegates* (Unreal Engine documentation).
- Unreal Engine Forums. *UE5 Cheat Sheets (C++, Blueprints, Editor).* <https://forums.unrealengine.com/t/ue5-cheat-sheets-c-blueprints-editor/533979>

**Patterns**
- git-amend. *How to use the Decorator Pattern (Card Game Example)* [video]. <https://www.youtube.com/watch?v=o5Iwu5wpINQ>
- Nystrom, R. *Game Programming Patterns* (chapters on Type Object, Command and Flyweight). <https://gameprogrammingpatterns.com>
- Gamma, E., Helm, R., Johnson, R., Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software.* Addison-Wesley.
- Steinboeck, M. (2017). *Game Design Patterns in Digital Card Games* [thesis].

**Editor tools and widgets (videos)**
- UE5 editor tools: <https://www.youtube.com/watch?v=m6mJ9r7ytks>, <https://www.youtube.com/watch?v=ovpiYkYFlPM>, <https://www.youtube.com/watch?v=wJqOn88cU7o>, <https://www.youtube.com/watch?v=zilYOy1w2b0>
- UE5 widgets: <https://www.youtube.com/watch?v=I84ehUwz_D8>

**Card prototyping tools looked at**
- nanDECK, Component Studio, Squib, Card Maker, Adobe Photoshop, GIMP.

**Tools used during the work**
- Unreal Engine documentation assistant (pattern research and summaries).
- Claude (AI coding assistant) for learning, reviews and cleanup.
