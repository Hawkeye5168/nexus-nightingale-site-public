# Notaroot — the receipt for your software

**A Sabre-Tek product** · recorded 13 December 2026
**Narrator:** synthetic voice (en-GB)
**Length:** approx. 11 minutes
**Scope:** a plain-English explanation of what Notaroot is, what it proves, and what it does not.

*Nothing in this episode is technical advice. Notaroot is a tool that records what was released and when.
It does not tell you whether software is safe, and this recording does not claim it does.*

---

## Cold open

Imagine you post something important. Not an email — a physical parcel. A contract, say, or a set of
drawings.

You put it in a box. You seal the box. And then you do something that people have done for hundreds of
years: you stamp the seal with wax, and you press your ring into it, and you write the date on the outside.

Now the person receiving it can see three separate things. That the box hasn't been opened. That it came
from you, because that's your ring in the wax. And roughly when it left your hands.

Three different questions. Three different proofs. And none of them tells you whether the drawings inside
are any good. That's a different question entirely, and no amount of wax answers it.

Software has exactly the same problem, and almost nobody solves it.

---

## The problem

You build software. You release version four point two. It goes out to customers, it goes onto devices, it
goes into the world.

A year passes. Maybe three years. And then someone asks a simple question.

Is this the build that shipped? Or: can you prove that what's running now is what you signed off?

If you're a small company, the honest answer is usually a shrug. You have a policy document. You have a
ticket in a system. You have someone's memory. You might have a spreadsheet that says "released on the
fourteenth".

None of those is evidence. They are records of what people intended. And they're easy to change —
deliberately or by accident.

This matters more than it used to, because in the UK, if you make a connected product, you're now required
to keep security information about it for ten years. In Europe, similar rules are arriving in stages over
the next two years. Ten years is a long time to keep a spreadsheet honest.

So the question isn't "do you have a process". It's "can you show me".

---

## Three questions, three proofs

Let's go back to the parcel, because the parcel gets it right.

**First: what's inside, and has it changed?** The wax seal answers that. If someone breaks it, you can see.

**Second: who sent it?** The ring pressed into the wax answers that. It's your mark, not a stranger's.

**Third: when?** The date stamp answers that — and crucially, it's applied by someone independent, so you
can't backdate it later.

Notaroot does all three, for software, using the same three ideas.

---

## How it works, without the maths

When you release software, you have a pile of files. Notaroot takes every single file and works out a
**fingerprint** for it.

Think of it as a fingerprint rather than a hash, because that's what it behaves like. It's a short string
of characters, and it's produced from the contents of the file. Change one letter, one comma, one byte,
anywhere in that file, and the fingerprint comes out completely different. Not slightly different —
completely.

That's the first proof. What's inside, and has it changed.

Then Notaroot takes all of those individual fingerprints and combines them into one single fingerprint for
the whole release. One number that represents everything you shipped. It's called the **root**, and it's
the heart of the product. Notaroot. The name is literal.

Then it **signs** that root. Signing is the modern version of the wax seal: it's a mathematical mark that
only your company can make, and anyone can check. If someone else produces a release and claims it's
yours, the signature won't match.

That's the second proof. Who.

Then — and this is the part most tools skip — Notaroot takes that signed root to an **independent
authority** and has it **notarised**. A timestamping authority. A separate organisation, with no interest
in your business, that signs a statement saying: this exact thing existed at this exact moment.

That's the third proof. When. And because the authority is independent, you can't change your mind about
it later. No backdating, no quietly re-issuing, no "we always said it was Tuesday".

---

## The bit that sells it

Here's the thing that makes this land with people. It takes about sixty seconds to show.

On our website there's a demonstration. It's a pretend release — three files, nothing real — and the
browser checks all three fingerprints and says they match. Green ticks.

Then you click a button, and it changes one single byte. One byte, in the browser's memory. Nothing on the
server changes at all.

And the record breaks. The fingerprint is now different. The root no longer matches. The page tells you,
plainly, that this is not the release the record describes.

That's the whole product in one click. Not "trust our software". Watch it fail, on demand.

---

## What it does not do

Now the important part, and I want to be careful here, because this is where companies like ours usually
start exaggerating.

Notaroot does not tell you whether your software is secure. It doesn't look for bugs. It doesn't test
anything. It doesn't prove the code is correct, or well written, or free from vulnerabilities.

It doesn't prove your build was reproducible. It doesn't prove a regulator has approved anything. And it
does not make you compliant with any law.

What it does is narrower, and worth more than it sounds: it proves that a specific set of files was
released, that they haven't changed since, that they came from your key, and that they existed at a
particular moment.

That's it. That's the claim. And it's a claim that can be checked by a stranger, which is why it's worth
something.

If a supplier tells you their tool proves your software is safe — ask them who audited it. Ours doesn't
make that claim, and we'd rather say so now than have you find out later.

---

## Who this is for

Mostly, small manufacturers. The company with thirty people making a connected device — a heating control,
an alarm, a charger, a sensor. They've been told they need to keep evidence. They've read the guidance.
And they've discovered that the guidance tells you what to keep, and not how to keep it in a way that
survives being questioned.

It's also for software companies whose customers have started asking awkward questions. The procurement
questionnaire that says: can you demonstrate control over your build process? That question is much easier
to answer with a page the customer can check themselves than with a paragraph of reassurance.

---

## Even if we disappear

There's one more thing, and it's the bit that decides whether this is a real record or just a nice idea.

The checking doesn't need us.

Every release comes with a small kit: the checking tool, the public key, and a page of instructions. That
kit runs offline. No internet connection, no account, no call to our servers. Anyone holding it can check
any release we ever made, and they can do it in ten years, when this company might not exist, when I might
not be here, when nobody remembers who made it.

That's deliberate. A record that depends on the company that made it isn't a record — it's a promise. And
promises expire.

---

## Withdrawing a release

One more small thing, because real software has a life after it ships.

Sometimes a release turns out to be wrong. A bug, a security problem, a mistake. It has to be withdrawn.

Notaroot keeps a revocation record: a note that says this release still stands, or this one has been
withdrawn. And when someone checks a release, that note is checked at the same time.

So the record doesn't just say "this shipped on the fourteenth". It says "this shipped on the fourteenth,
and it still stands" — or "it shipped, and it has since been withdrawn". Those are different answers, and
a customer deserves the true one.

---

## The closing

So. Notaroot. A fingerprint for every file, one root for the release, your signature on the root, and an
independent authority's stamp on the time.

The receipt for your software. Something you can hand to a customer, a distributor, or an auditor in five
years' time, and say: here, check it yourself. You don't have to trust me. You don't have to trust
anything I've told you in this recording.

That's the point. The whole point. If you have to trust us, we've failed.

---

*Notaroot is a product of Sabre-Tek Limited, registered in England and Wales, company number one six nine
zero five three three zero. This recording describes a tool for recording releases. It is not security
advice, it is not a certification, and it is not a statement that any software is safe. Find the
demonstration at sabretek dot ltd, forward slash verify, forward slash demo.*
