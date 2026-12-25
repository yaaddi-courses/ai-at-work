# How a chatbot writes, and what it can and cannot remember

**Covers:** Chatbot, Next-word prediction, Knowledge cutoff, Token, Context window, Memory, context rot

## Fluent is not the same as true {#overview}
A chatbot can write a polished paragraph on almost any topic in seconds. That fluency is easy to mistake for knowledge. To use these tools well, it helps to know how they actually produce text, what they can see while they do it, and what they cannot know. Here is how it works in plain terms.

## Chatbot {#chatbot}
You have probably used one already: a program you talk to, by typing or speaking, which answers in conversation. Chatbots have existed for decades and used to follow scripts. Modern ones are powered by large language models, so they can respond to nearly anything you write. Behind the friendly chat window there is a text generator that produces a reply to the conversation so far.

## Next-word prediction {#next-word-prediction}
How does the generator write? Next-word prediction is the answer. The model looks at the text so far and estimates which piece is most likely to come next. It adds one piece, then repeats, again and again, until the answer is complete. It is like the suggestions your phone's keyboard offers, but vastly more capable, because it has seen enormous amounts of text.

This explains the main strength and the main weakness. Because it has seen so many patterns, it writes fluent, well-organized text. But it is choosing what sounds likely, and it is not looking facts up. It can therefore produce a confident sentence that is false. The model has no built-in check on whether what it writes is true.

## Token {#token}
The model does not read letters or whole words. It reads tokens, small chunks of text, often a short word or a part of a longer one, one at a time. In English, a token is roughly three-quarters of a word, so 100 tokens is about 75 words. Common words are one token, and rare or long words are split into several. Other languages and code often use more tokens per word.

Tokens matter because limits and prices are counted in them, and because the model "sees" the text as tokens, not letters. That is why it can be surprisingly weak at tasks like counting the letters in a word.

## Context window {#context-window}
The model can only keep so much text in view at once, and that limit is the context window. It covers your messages, the earlier replies and any documents you paste in. Everything inside the window can influence the answer. Everything outside is invisible to the model.

Windows differ between tools and have grown a great deal, from tens of thousands to a million or more tokens. Even before you hit that limit, very long chats can suffer from context rot. The model loses focus on buried details, and past the limit, old parts drop out. Starting a new chat with a short summary often works better.

## Memory {#memory}
Some chatbots can save facts about you between separate conversations, such as your job, your preferences or your family's names, so you do not have to repeat them. That feature is called memory. It is different from the context window, which lasts only for one chat. Many popular chatbots now offer memory, including in free versions, and some can draw on your past chats. It may already be switched on, so look in the settings.

Check what the tool has saved, and whether you can view, edit and delete it. A saved fact can be wrong, or private, or no longer useful. Do not rely on it for anything sensitive.

## Knowledge cutoff {#knowledge-cutoff}
The model learned from text collected up to a certain date, and it has no training data after that. That date is the knowledge cutoff. Anything that happened later is unknown to it, unless the tool can search the web. A model with a cutoff last year may confidently describe "the latest" version of something that has since been replaced.

Check the tool's model documentation or update notes for its cutoff date instead of asking the chatbot to guess it. Also check recent facts, such as prices, laws and news, by searching the web or checking a current source.

## A worked example {#example}
You paste a 15,000-word report into a chatbot with a 128,000-token context window, and ask for a summary. Let's see what happens as the chat grows.

1. Convert words to tokens: 15,000 divided by 0.75 is about 20,000 tokens.
2. Add your question and reply: say 500 more tokens, so 20,500 fits easily.
3. Continue all afternoon with four more reports and follow-ups. The chat passes 100,000 tokens.
4. Context rot sets in: if you ask about costs in the first report, the chatbot may miss or confuse that detail. Past 128,000 tokens, something has to give: the tool may drop the oldest text, summarize it or refuse more input.

A better plan: summarize each report in its own chat, then paste the short summaries into a new one.

Similarly, if you ask "who won last night's game?" and the model's cutoff is a year ago, the answer cannot be reliable, however fluent. A tool that can search the web can look it up.

## A common mistake {#mistake}
A common slip is treating a smooth answer as a checked answer, or assuming the chatbot remembers everything you ever said. Neither is true. It predicts plausible text, and it sees only what is in the window and in its saved memory.

## Key points {#key-points}
- A chatbot is a conversation tool that is built on a language model.
- It writes by predicting the next piece of text, so fluent text can still be false.
- Tokens, about three-quarters of a word each, are the units for limits.
- The context window is what it can see now. Memory persists between chats. The cutoff is where its knowledge ends.
