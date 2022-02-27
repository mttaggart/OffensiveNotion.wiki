Some frequently asked questions!

---

#### **Q: Why aren't my commands running?**

A: Generally speaking, this means that they are either set in a child block of another block or are evaluated as already having been run. To fix this, always make sure your command To-Do blocks are always set to the furthest left on the page that they can go (i.e., hit backspace a few times until it is at the very beginning of the left side margin). If that still doesn't work, simply delete and retype the commands. Copy/paste sometimes does not work for this purpose so if that's the case, type them all out by hand.

#### **Q: How OPSEC safe is this C2?**

A: We made a whole page on that subject, check it out [here](https://github.com/mttaggart/OffensiveNotion/wiki/7.-OPSEC-Considerations).

#### **Q: Why doesn't this C2 have [insert sophisticated red teaming shenanigan/TTP]?**

A: Two answers here. One is that we may be in the process of adding it over time. But two is that we may have no plans to add it at all. We've already worked very hard to include core C2 features in this platform, with plans to add more. But we can't work on this full time and some features are simply too much of a time commitment to implement.

#### **Q: What was the inspiration for this C2**

Full A: Read the [blog post](https://medium.com/@huskyhacks.mk/we-put-a-c2-in-your-notetaking-app-offensivenotion-3e933bace332)!

A: In min January 2022, I (HuskyHacks) discovered [this](https://twitter.com/HuskyHacksMK/status/1483239358329151491) about the Notion app. TL;DR: files added to a private Notion page are held in an S3 bucket and if you can get the link for that resource, you can send it to anyone and they can see it even if they don't have access to your notebook. This is basically an unlimited engine for high-trust phishing via S3 links! So that got the ball rolling on looking at the security aspects of Notion in the first place.

Then, Taggart formed a prototype POC for using the Notion API from a Python script. He did this on stream. It's a really good stream so check out parts I and II [here](https://www.youtube.com/watch?v=wOecS9zF7t4&ab_channel=TaggartTech) and [here](https://www.youtube.com/watch?v=BbA9rs_rs1M&t=7392s&ab_channel=TaggartTech). Many laughs were had by all.

But after the memes subsided, we realized that the general concept here was a LOTS (living off trusted sites) goldmine. So we rolled out on making the real deal. The first agent was going to be written in Nim but we hit some major roadblocks. Then we wrote the agent in Rust and it worked like a charm.