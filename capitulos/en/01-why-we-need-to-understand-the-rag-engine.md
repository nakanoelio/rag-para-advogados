> Source: Elio Nakano, *RAG for Lawyers*, v.1 en-US — CC BY-NC-SA 4.0

# Chapter 1 — Why We Need to Understand the RAG “Engine” (and Not Just Push the Button)

You have probably pushed the button on some AI tool and thought:

- “There. Now that I’ve asked the AI to draft the contract, it’ll take care of everything.”

It works. Sort of.

The problem is that when the answer comes out wrong, you don’t really know why. Was it the tool? Was it the way you asked? Or did the AI simply “come up with” a clause that didn’t exist?

Then, in your AI class, you learned that to help work around this problem we can use Retrieval Augmented Generation, also known as RAG. But then the next slide moves on to another subject, and you’re left wondering how RAG actually works.

Understanding the RAG engine isn’t about becoming a tech expert. It’s about no longer treating the tool as a magic black box and starting to understand what it is doing with your documents. That way you know when to trust it, when to be suspicious, and what to ask the IT team (or the vendor) for when something doesn’t work right.

## What you need to know before going any further

To get the most out of this book, you should already have a basic grasp of some of the concepts circulating in the world of artificial intelligence today. We won’t explain each of them here. We assume you have heard of them and understand, at least in broad terms, what they mean.

You should be familiar with:

- What Artificial Intelligence (AI) is
- What Generative AI is
- What LLMs (Large Language Models) are
- What Hallucinations are
- What Bias in AI models is
- The idea of a Context Window
- Prompt Engineering
- Human in the loop
- The main risks of using AI in a professional setting (especially data leaks and lack of reliability)
- AI Governance and Compliance.

If these terms still sound completely foreign, it’s worth skimming some introductory material before moving on. If you already use AI tools day to day and have ever been suspicious of an answer, you probably already know enough to follow the rest of the book without any trouble.

> **Analogy — The analogy that will guide us**
>
> Think of your company’s legal department files: contracts, standard templates, policies, legal opinions, playbooks, drafts, minutes.
>
> Today, those files sit in a folder (or several) that someone has to open, read, and remember. A good intern does that. A hurried intern guesses.
>
> RAG is like turning all of those files into a smart index. Instead of the intern having to remember where each clause is, there is a system that, every time someone asks a question, automatically goes to the right documents, pulls the relevant passages, and only then puts the answer together.
>
> It’s the intern who never forgets to open the folder — and who opens the right one.

## The problem RAG solves in legal

Generic AI (the kind you use without connecting it to your files) doesn’t know your contracts. It hasn’t read your company’s approval authority policy. It doesn’t know that you don’t accept unlimited indemnification in software contracts. It hasn’t seen the law firm’s opinion that already analyzed that change-of-control clause. It also doesn’t know it is supposed to use the firm’s standard template.

It answers based on what it “saw out there” during training. Sometimes it gets it right. Often it makes up a generic, convincing version of what ought to be written.

In corporate legal, this is especially dangerous, because the right answer is almost always inside the company’s own documents, not in the market average.

## Why RAG still matters (and why it’s worth understanding the basic mechanism)

Even with increasingly capable models, RAG is still necessary because generic AI doesn’t know your documents. It hasn’t read the contract signed yesterday, hasn’t seen last week’s amendment, and doesn’t know which version of the internal policy is in force. Without a mechanism that forces it to consult the actual files, it answers based on what it “remembers” in general terms — and in legal, that often means making things up or generalizing.

RAG also has its own flaws and problems. Its quality depends directly on how the documents were extracted and split up. If the knowledge base is outdated, messy, or has mixed-up versions, it will confidently hand back bad material. Similarity search isn’t perfect: it may bring back a similar clause from the wrong contract, or miss the exception that was in the next paragraph. There is also the risk of adding noise to the context — barely relevant or only marginally similar pieces that end up being delivered along with the good material and can muddle the answer. In the end, the answer still needs to be validated by a human. RAG reduces fabrication, but it doesn’t eliminate responsibility.

Evolutions of RAG and other methodologies have emerged precisely to overcome these shortcomings — improving the selection of what gets retrieved, reducing noise, increasing precision, and handling complex questions better. Even so, the foundation is still the same fundamental flow.

It is precisely because of these limitations, and the improvements that came afterward, that it’s important to understand the basic mechanism. When you know how text becomes a chunk, how a chunk becomes an address of meaning, and how the search chooses what to deliver, you stop treating the tool as a black box. You can tell when an answer comes out odd, you know where the process may have failed, and you can have better conversations with whoever implements or maintains the system. In corporate legal, understanding basic RAG isn’t about becoming a techie — it’s about knowing when to trust, when to be suspicious, and how to keep control over the material that underpins the answers.

## The RAG flow in one sentence

We turn documents into chunks, turn the chunks into “maps of meaning” (it looks like magic, but it’s math), store those maps, and, when a question comes in, look up the most similar chunks before answering.

That’s it. The rest of the book simply explains each part of that sentence, calmly and with contract examples.

## What you will learn (and what we won’t overcomplicate)

You will understand, in practical terms, the basic concepts of:

- How documents are prepared (extraction and chunking).
- How text becomes something the machine can compare by meaning (and not just by matching words).
- How the search finds the right passages.
- How the final answer is put together using those passages.

The main concepts we will cover are: Extraction, Chunking, Embedding, Vector Databases, Similarity, Retrieval, and Context.

What we deliberately won’t overcomplicate: math, formulas, details of how models are trained, advanced RAG architectures (such as agents, graphs, or multi-step systems), and anything that requires programming knowledge. The goal is for you to understand the basics of how RAG works — enough to use it, evaluate it, and talk to the people who implement it — not to build the system from scratch. That is also why we chose a more informal style rather than the usual legal formality.
