---
title: Whatever Is Not Computable Is Not Solvable
author: Ziyue Li
date: '2026-12-20'
description: Why Penrose is wrong, why intuition is computation too, and what that says about the world.
image: images/2026/computability-banner.jpg
categories:
- AI
- Math
- Philosophy
toc: true
---

*[中文版](2026-12-20-whatever_is_not_computable_is_not_solvable-zh.md)*

![](images/2026/computability-banner.jpg)

Said the other way around: **whatever can be solved, can be computed.**

I know the first reaction: push back. It sounds like I'm saying Einstein and Gauss were only following rules. But notice where that pushback comes from. It isn't an argument. It's a feeling that the mind, or consciousness, is somehow sacred, special, even a little magical. There must be *something* in there that no machine can have: intuition, insight, the flash of genius.

Then AI happened. In a few years, machines went from struggling with simple logic puzzles to cracking top-level math problems.

As far as I can see, there is only one serious argument against the claim: Roger Penrose's. As AI keeps advancing, I think more and more people will come to see that he is wrong. But a feeling isn't enough. So in this post I want to take his logic apart, step by step, and push the reasoning to the end. Pushed to the end, the conclusion is close to obvious. You could even call it a truism.

And at the end, I'll take the same claim out into the real world, where it leads to a deeper question: **how does the world itself run?**

## What "computable" and "solved" mean

Let me first pin down two words.

"Computable" has nothing to do with computers. In 1936, Alan Turing pinned down what a "mechanical method" is by imagining a person with pencil and paper. (Back then, "computer" was a job title.) A method is computable if:

1. It is a finite list of exact rules.
2. You follow the rules one step at a time.
3. Each step is so simple that a careful clerk with no special talent could do it, and anyone could check it.
4. If you follow it correctly, you get an answer after a finite number of steps.

By "solved" I mean: you have an answer, *and* a way to show it's right that someone else can check. Not a hunch. Not "trust me."

One distinction matters a lot here. The world "answers" things all the time just by happening. The weather doesn't calculate anything. It just happens. That's not what I mean by solving. A solution is something *we* come up with: a model, an equation, a proof, or a prediction good to some accuracy, written in the language of math and logic so that someone else can follow it and check it. The forecast is a solution. The storm is not.

What about analog computers? Just build a physical system that behaves like your problem, and watch what it does. A classic example: dip a wire frame in soapy water, and the film settles into the smallest possible surface for that frame. That's a clever experiment and a great source of hints. But by itself it's a measurement, not a solution. To turn it into one, you need a reason to trust that the system really matches your problem, and you can only read the result to a finite number of digits. That reasoning and that reading are, again, steps someone can check. So any solution we can come up with, or more precisely, any method that takes us from a question to an answer we can explain, is computable by definition. How the world itself runs is a different question. I'll come back to it at the end.

Checking is clearly computation. Mathematicians now do it literally: in 2022, a program called Lean checked, step by step, a hard new theorem by Peter Scholze and Dustin Clausen, with no "understanding" at all. And this works for mathematics as a whole. Math is the study of every kind of logic we can think of, and any proof in it can, in principle, be written in Lean as a chain of steps a computer can check. So mathematics itself, as far as we can do it, is computable. (Gödel's limits, which come later, still apply, but they apply to everyone.)

Is this the right definition? In the 1930s, Turing, Alonzo Church and Kurt Gödel defined "mechanical method" in completely different ways, and all three turned out to be equivalent. This is the **Church-Turing thesis**: anything a mechanical method can do, a Turing machine (an idealized computer) can do. In 90 years, nobody has found a counterexample.

One common confusion: Turing also showed that no single program can tell, for *every* program, whether it will stop or run forever. That doesn't mean "machines can't, but humans can." It means *nobody* has one method that works for every case.

## Every way of finding an answer is computation

Checking is computation. Almost nobody disputes that. The real objection is about *finding*: "Fine, checking is mechanical. But coming up with the idea? That's intuition. A sudden flash. It comes from somewhere outside logic, outside the system."

This is the misconception I most want to clear up, because the whole debate rests on it.

People picture computation as slow, explicit steps, and intuition as the opposite: fast, wordless, mysterious. But today we have a ready-made example. Modern AI runs on "intuition." We don't fully understand how it gives rise to intelligence, but we know exactly how it works mechanically: every step it takes is a simple calculation.

### How a neural network works

A neural network is a web of many simple units. Each connection between two units has a number, called a *weight*, that says how strongly one unit affects the next. A large model has billions of weights. Input ➡️ output, and in between:

- The input (some text, or a Go board) is turned into numbers.
- Each unit multiplies each incoming number by its weight, adds them up, and applies a simple rule (for example, "if the total is negative, output zero").
- The result passes to the next layer. After many layers, an answer comes out, such as how likely each possible next word is.

To *learn*, it starts with random weights. You show it an example, compare its output with the right answer, and nudge every weight a tiny bit in the direction that shrinks the error. Repeat billions of times.

Nobody writes rules about grammar, physics or logic into it. But to predict well across trillions of words, it can't just memorize. There's far too much. It is forced to *compress*: to find the patterns underneath, like how facts connect and how an argument goes from one step to the next. That knowledge ends up condensed in the weights.

So a new problem goes in, and an answer comes out, with no visible reasoning steps. From the outside, that is no different from intuition.

The most famous example: in 2016, against Lee Sedol, AlphaGo played its "move 37." By AlphaGo's own estimate, a human would play it about 1 time in 10,000. Commentators called it unprecedented, creative, even beautiful. If that isn't intuition, I can't think what is.

Now check it against the four conditions. Everything the network does is a multiplication, an addition, or a rule like "negative becomes zero." Finite exact rules, one step at a time, each easy to check, done in finite time. A clerk with a pencil could, in principle, carry out every step of move 37. It might take thousands of years, but no step would need "insight."

So AI intuition is 100% computation. It just doesn't *look* like rule-following, because the rules live at a level you can't see: they're about numbers, not about Go.

### How human intuition works

Your brain is also a network: about 86 billion neurons, joined by synapses. Each neuron gathers signals from others and "fires" when they're strong enough. Learning works largely by changing the strength of these connections. Real neurons are far messier than artificial ones, but the principle is the same: experience is stored in connection strengths, and answers come from signals flowing through them.

Psychology tells the same story. Chess masters who glance at a real game position for about five seconds can rebuild it very accurately. But in a famous 1973 study, William Chase and Herbert Simon showed that with pieces placed *randomly*, masters do no better than ordinary players. They don't have better memories. They have a huge store of learned patterns. Simon's summary, which Daniel Kahneman also quotes in *Thinking, Fast and Slow*: "Intuition is nothing more and nothing less than recognition."

That's all intuition is: experience condensed into connections, fast pattern matching, an answer with no visible steps. It's the same structure as the network. It feels mysterious only because we can't watch our own neurons work. Our awareness gets the result, not the process.

### Generate, then check

The mathematician Henri Poincaré tells a famous story. After weeks of hard work on a problem, he was getting on a bus: "At the moment when I put my foot on the step, the idea came to me." Then: "On my return to Caen, for conscience' sake, I verified the result at my leisure."

That's the whole process. Intuition proposes, and careful logic checks. AI now works the same way. In 2024, Google DeepMind's AlphaProof reached silver-medal level at the International Mathematical Olympiad: a neural network proposed proof steps, and Lean checked them.

Both halves are computation. So the whole act of solving, finding plus checking, is computation.

And if someone still insists human intuition is different, there's a backstop. If a checkable solution exists, a completely dumb machine can find it too: list every possible text in order (length 1, then length 2, and so on) and check each one. It might take longer than the age of the universe, but that's a question of cost, not of possibility.

So whatever intuition is, it can't solve anything computation can't. At most, it's faster.

We don't yet know every detail of how the brain produces intuition, but we don't need to. We now have machines with intuition, and we know exactly what they're made of: computation. In short, all intuition, human or machine, is computation, and what computation can't solve, intuition can't either.

### What about emotions?

Some will say: fine, intuition is pattern matching. But emotions? Love, fear, a sudden "irrational" outburst? Surely those are beyond computation.

I don't think so.

Emotions don't come from nowhere. Anger, fear, love and jealousy have causes, triggers and regularities. That's why a good friend, a novelist or a language model can often predict how someone will feel. Even our "illogical" behavior isn't lawless. Psychologists have mapped our biases in great detail (Kahneman's book is full of them), and they are *systematic*: people get things wrong in the same ways, again and again. That is exactly what makes them predictable. The patterns behind emotions are more tangled than the rules of logic, too tangled to write down by hand, but not beyond learning. And whatever can be learned can be computed.

As AI gets bodies, faces and voices, I expect humanoid robots to learn these patterns too, and to show something that works like fear, joy or attachment. Whether it "feels" the way we do is another question. But it may well show us that emotions aren't exclusive to humans or animals.

To me, this points to something deeper. A thought, a hunch, a feeling: none of them depends on the stuff it runs on. The same pattern can live in neurons or in silicon. In the end, everything is information. Information is more fundamental than the material.

## Penrose's argument

Apart from the feeling that the mind is magic, there is really only one serious argument against all this. It comes from Roger Penrose, who won the 2020 Nobel Prize in Physics for his work on black holes.

His view is that what the human mind does, a computer can't do, even in principle. He doesn't just say the mind is special. He gives a logical argument, across several books, such as *The Emperor's New Mind* (1989) and *Shadows of the Mind* (1994), built on **Gödel's incompleteness theorem** (1931). So first, Gödel's idea in four steps:

1. Take any **formal system** F: a fixed set of starting assumptions (*axioms*) plus fixed rules for deriving new statements, where F can do basic arithmetic.
2. Gödel showed how to build, inside F, a sentence G that in effect says: **"This sentence cannot be proved in F."**
3. If F could prove G, F would contradict itself: G says "I can't be proved," yet here is a proof. So, **as long as F never contradicts itself** (we call that *consistent*), F cannot prove G.
4. But "F cannot prove G" is exactly what G says. So G is true, and F can't prove it.

Penrose's reasoning: suppose my mind is some formal system F. I can follow these steps and *see* that G is true, but F can't prove G. So my mind isn't F. Since F could be any system, my mind isn't any system. In 1994 he summed it up: "Mathematicians are not using a knowably sound calculation procedure in order to ascertain mathematical truth." ("Sound" means it never leads to a false conclusion.)

Notice what this "seeing" is: mathematical intuition, the very thing the last section was about. He goes on to claim it comes from new, non-computable physics: a gravity-driven quantum "collapse" that, with the anesthesiologist Stuart Hameroff, he places in tiny structures inside brain cells called microtubules (the "Orch OR" theory).

It's a clever argument. But in my view, its logic has a hole.

## Why Penrose is wrong

The shape of his argument is:

- A system can't see past itself.
- The human mind can see past *every* system.
- So the mind isn't a system.

The problem is the second line. Nobody has ever shown that the mind can see past *its own* system. What can be shown is only that it sees past *other*, smaller systems, and machines can do that too. Take the whole of logic and mathematics that we have learned (mathematicians usually write it down as set theory, ZFC). We can't step outside it to prove it's consistent. We just trust it.

⭐ 1. **The hidden assumption.**

Go back to step 3. G is true only *if F is consistent*. So what Penrose really sees is only: "if F is consistent, then G is true." To use this on himself, he'd have to be 100% sure that his own reasoning never contradicts itself, and he'd have to write down exactly which system his brain *is*. Nobody can do either.

Gödel's *second* theorem says a consistent system can't prove its own consistency, and that holds for people too. The logician Gottlob Frege spent years building a foundation for all of mathematics, and in 1902 a letter from Bertrand Russell showed that the whole system contradicted itself. As the philosopher David Chalmers put it: "Perhaps we are sound, but we cannot know unassailably that we are sound."

⭐ 2. **"Stepping outside" is just adding a rule.**

"Stepping outside" F really means adding one more assumption: "F is consistent." In that bigger system, call it F+, the proof that G is true is completely mechanical, and a computer can check it. And F+ has its own Gödel sentence, and so on. It's a ladder, and each rung is a bigger rulebook. When Gerhard Gentzen proved the consistency of arithmetic in 1936, he used a stronger principle: he climbed one rung, with an ordinary, checkable proof.

So what is at the top of the ladder? Logic and mathematics itself: everything we have learned about how to reason (mathematicians usually write it as set theory, ZFC). That is the rulebook Penrose uses when he "sees" that a Gödel sentence is true, and it can't prove its own consistency either. We trust it because it has always worked, not because we stepped outside it.

So the picture isn't "humans outside, machines stuck inside." Everyone stands on some rung, sees clearly what's below, and can't prove the rung under their own feet. For humans, the top rung is our own logic, and we can't step outside it any more than a machine can step outside its rules.

⭐ 3. **Humans and AI are on the same level.**

That leaves one question: whose rulebook is bigger? Penrose compares a person who knows a lot of logic with a machine that reasons inside one narrow set of axioms. That isn't a fair fight. And he misses one thing: the human rulebook is learned.

When you understood the Gödel sentence a few minutes ago, you used logic you learned from teachers and books, condensed in your neurons. The "seeing" is just recognition built on that. The brain, like AI, is at heart a condensation of what it has learned about the world. So the mind as a "system" isn't a set of hard-coded axioms. It is the "rules of the world" it has learned.

And learning itself is a climb. Penrose's step, accepting "the old system is consistent" and moving up a rung, is exactly what learning does. Keep learning, and whether you're a person or a neural network, you end up on the biggest rung there is: the world itself. The most you can learn is everything logic allows. Nothing prevents that. Of course, learning is still computation, so Gödel's limits apply to it. But they apply to us in exactly the same way.

In fact, it's already happening. You can ask an AI about Gödel's theorem today, and it can reason through the whole argument and apply it to new problems. That itself is strong evidence that its "understanding" is on the same level as ours. Its biggest rulebook, like ours, is logic and mathematics (ZFC, say), and that rulebook can't prove its own consistency or soundness either. If the world has truths no rulebook can reach, they are out of reach for both of us. I can't think of any "non-algorithmic truth" that only humans could grasp and AI couldn't.

⭐ 4. **Quantum mechanics changes the cost, not whether there's a solution.**

To be clear, this point isn't a rebuttal of Penrose. He doesn't use quantum mechanics as we know it as his argument. What he needs is *new* physics that nobody has confirmed: "maybe some undiscovered physics isn't computable, and maybe the brain happens to use it" (more on that in the next section). But many people hear "quantum" and assume it means mysterious and non-computable. So this is just an explanation for the reader, and one I think Penrose himself would agree with.

Quantum mechanics brings in randomness, but the probabilities still follow a precise equation (Schrödinger's equation), and an ordinary computer can follow it. In 1985 David Deutsch showed that a quantum computer can't compute anything an ordinary computer can't. It is only faster at some things, sometimes much faster, but that's a question of cost, not of possibility. (The technical name is "BQP is contained in PSPACE.") As for "true randomness," I can't see how it makes any real difference. A lucky guess still has to be checked, and checking is computation.

## The objections that remain

A few objections are left, but none of them shakes the claim.

⭐ 1. **Unknown physics.** Maybe some laws of nature aren't computable, and the brain happens to use them. That's Penrose's bet. It is a possibility. I think it's very, very unlikely: in 2000, the physicist Max Tegmark calculated that quantum states in the warm, wet brain fall apart far too fast to affect thinking (Hameroff's team disputes this). But even granting it, the claim stands. If the brain can use such physics, in principle so can machines. And any answer it gives is either checkable, so the dumb list-and-check machine could have found it too, or not checkable, so nothing has been solved.

⭐ 2. **"The Church-Turing thesis isn't a theorem."** True, and it can't be one, because "a step anyone can follow and check" isn't a mathematical object. But in 90 years, every model of computation anyone has proposed, from Church's to quantum computers, has turned out to compute exactly the same things. Any method that can be written down and checked is a computation.

⭐ 3. **"Isn't this winning by definition?"** I defined "solved" as "checkable." That's not a trick. It's the standard math and science already use: a result counts only when other people can check it. Anything less is a hunch.

⭐ 4. **"Today's AI can't do everything we can."** Agreed, not yet. Getting AI to learn everything we know may still take more data and better training methods, and that may be a hard engineering problem. But it's only a matter of time, not something impossible in principle. In principle, it can learn everything we can learn.

## The conclusion

So let me say it plainly.

Every way of solving a problem, coming up with the idea or checking it, is computation. Intuition is computation: knowledge condensed in a network, whether the network is made of neurons or of numbers. Emotions are learnable patterns. Penrose's "seeing" is a climb up a ladder of rulebooks, a ladder machines can climb too, and nobody, human or machine, can step off the top rung. Quantum mechanics changes the speed, not whether there's a solution. And any solution that can be checked, a machine can find.

There is no back door. There is no magic in the mind that escapes the rules.

**Whatever is not computable is not solvable.**

Not for machines, not for us, not for anyone.

This doesn't make the mind smaller. Quite the opposite: it means what we do can be understood, rebuilt and extended, and AI is only starting to show us that. Those who still say AI only learns existing knowledge and can never truly understand or create are already being proven wrong.

## Going deeper: Is the world computable?

So far I've applied the claim to us: to every solution we can come up with. Everything we perceive follows rules: the planets, a proof, a chess master's hunch, even our emotions. And whatever follows rules can, in principle, be learned and recreated by computation. To me, that's the most amazing fact about the world: it is logical. As Einstein put it in 1936: "One may say 'the eternal mystery of the world is its comprehensibility.'"

So only one question is left: how does the world itself *carry out* these rules? Remember the distinction from the start: the forecast is a solution, the storm is not. The storm just happens. But how does it "happen"? What carries out the rules?

⭐ 1. **Computation is bigger than our computers.**

When we hear "computation," we usually picture the machine in your laptop. It's built on a design by John von Neumann from the 1940s, with a central clock: with every tick, the whole machine moves one locked step forward. But that's only one way to compute. A quantum computer works differently. Its bits are linked into one quantum state that evolves as a whole. In 1982 Richard Feynman put it bluntly: "Nature isn't classical, dammit, and if you want to make a simulation of nature, you'd better make it quantum mechanical." And there may well be ways to compute that nobody has imagined yet. Turing's clerk with pencil and paper is the right model for *our* solutions. It doesn't have to be the model for how nature runs.

⭐ 2. **Nature isn't bound by a clock.**

Take the weather. It is chaotic: a tiny change at the start keeps growing until it changes everything. This is the meteorologist Edward Lorenz's "butterfly effect." A clocked simulation can't make its time steps infinitely small, and its numbers can't have infinitely many digits, and each tiny rounding error is a butterfly. So no computer can follow the real weather exactly for long. (A forecast to some accuracy is still a real solution.) But the atmosphere itself has no such trouble. It runs every moment at full detail, with no rounding and no lag.

Stephen Wolfram calls this kind of thing **computational irreducibility**: for many systems there is no shortcut, and the only way to know exactly what happens is to go through every step. For the weather at full detail, that means the only way to know it exactly is to let it happen.

⭐ 3. **Nature isn't exact either, but space-time is not a grid.**

You might say nature itself isn't infinitely precise. That's true. Heisenberg's uncertainty principle says a particle's position and momentum can never both be sharp. And at the Planck length, about 1.6 × 10^-35 meters, our theories stop working, because to probe a smaller distance you'd have to pack so much energy into so small a place that you'd make a black hole.

So is the universe a grid, with the Planck length as its pixel? No. A grid has special directions and a special frame of reference. Relativity says there are neither, and experiments agree with astonishing precision: in 2009, NASA's Fermi telescope caught a burst of gamma rays whose light had traveled for billions of years, and high-energy and low-energy photons arrived within about a second of each other. That ruled out the simplest grid-like models of space. Nature is fuzzy at the bottom, not pixelated.

⭐ 4. **The universe has no single clock.**

A computer needs a clock. The universe doesn't seem to have one. In relativity there is no universal "now": observers moving differently disagree about which distant events happen at the same time. Only the order of cause and effect is agreed on. Each thing runs in its own time, following the same laws.

The physicist John Wheeler had a bold guess in 1989, called **"it from bit"**: every particle, every field, even space-time itself, at bottom comes from information. That fits what we saw with emotions: information first, material second. But it only makes the question sharper. If the universe processes information, what is it running on? And how does it "tick"?

The universe doesn't run like any computer we know. It has no global clock, no grid, no rounding errors. It just follows its laws, everywhere, at once. What is running it all? I don't know. Nobody does.

But we do know one thing. As long as the universe follows its laws, it must be carrying out *some* kind of computation, in some fashion. So the real question isn't whether the universe computes. It's whether *we* can reproduce that computation, to any accuracy we like. That's what being solvable means.

The chaotic system is the sharpest test. Maybe to reproduce everything about the weather, we'd have to go all the way down to the level of reality itself and compute there. If we can, we'll do it. If we can't, there's a computational wall. But even then, nothing could do better. Our brains, our math, our machines, our experiments: all of them are inside this universe, inside its laws. If we can't compute it with everything we have, nothing can solve it for us. We can only wait for it to happen.

So even at the edge of physics, the conclusion holds. Nature runs it every second, but as long as we can't compute it, it has no solution for us. Because everything we do is computation.

**Whatever is not computable is not solvable.**
