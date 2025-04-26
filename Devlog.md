Translated from Spanish by [🌐💬 Aphra](https://github.com/DavidLMS/aphra).

# Announcement - #1

Published Apr 26, 2025

A few weeks ago, I was creating a chatbot demo that would respond to potential customers using information from a company's website. I extracted all the text from it and added it to a RAG index, to enable the retrieval of relevant information for any request to the chatbot.

Everything was going well until I came across a series of PDF catalogs on the website. What now? Lots of useful information, relevant images... All scanned pages. Therefore, text extraction yielded no results. I tried running OCR on it, but besides being full of inaccuracies, it returned all the text jumbled together and chaotically.

Ideally, if a customer asks about something that appears in the catalog, the language model could indicate: "you can see an image of the product and other similar ones on page 12 of the catalog," and link to it. I set it aside for the moment, omitting that information from the RAG index.

A couple of weeks ago, I looked for information about this again. I know there are quite a few innovative solutions for converting PDFs to Markdown using new models, with very promising results. I explored options like MinerU, MarkItDown, Nougat, and Vision Parse. They used a combination of LLM for text and VLM for document images, trying to replicate the document's content in Markdown as accurately as possible. Vision Parse was especially good at this. But the result wasn't anything like what I was looking for. Because the catalog wasn't a simple text document with interspersed images. Each page was a full-sheet image, with different photographic compositions of the products and some accompanying product data.

What I needed was a detailed and contextualized description, page by page, of what was in the catalog. This way, the LLM would have access to the same information I would perceive when looking at the page. I needed a description that would allow someone who isn't seeing that page to form the most accurate mental image possible. I know there are visual reasoning models capable enough for this, allowing me to make queries page by page. But it was very slow. Since I couldn't find any open-source application that did exactly that, I created and published one: It's called DescribePDF.

DescribePDF not only serves to describe documents like catalogs that aren't well-suited to text conversion via other methods, it can also explain what a PDF contains to a person with visual impairments.

Although I've created a version for local execution, if you don't have a computer with significant graphics processing power, I recommend the version that works with OpenRouter. You can try it for free without adding your own API key for a limited time at https://huggingface.co/spaces/davidlms/describepdf.

I hope you like it! Any suggestions for improvement or recommendations of other applications that are more convenient for this use case are more than welcome.

Source: https://www.linkedin.com/posts/david-romero-santos_describepdf-a-hugging-face-space-by-davidlms-activity-7321815000854020097-zCZs