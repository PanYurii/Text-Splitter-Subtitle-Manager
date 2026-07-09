# Text Splitter&Subtitle Manager
For working with AI translations and more. An adaptive utility designed to slice and manage text data for seamless AI processing.

**The Story**

The idea for this program was born when a friend and I wanted to translate movie subtitles into our native language—one that rarely gets official subtitle releases. He built a great subtitle extractor ([find it here](https://github.com/fromdisposition/SrtExtractor)), but we immediately hit a wall: the AI models doing the actual translation kept complaining that the text layout was too long, constantly asking to split it into smaller pieces. Doing this manually with a standard text editor is a nightmare. You have to scroll through an endless column of SRT blocks, select chunks, remember where you left off, and repeat. Even with Notepad++ (which is still a fantastic tool), it lacked the semi-automation I desperately wanted.

But the friction of manually extracting text chunks wasn't even the biggest issue. The real nightmare was what I now call the **"AI Factor."** No matter how many strict negative prompts I used, the AI—in addition to translating—almost always messed up the subtitle block numbers and timeline chronology. This completely ruined the file and made watching the movie impossible. On top of that, the AI would frequently come up with its own "brilliant ideas" to merge separate lines or alter dialogue structures. Thus, my only choice was to build my own utility that would do exactly what I needed it to do.

I am not a coder. I am not a programmer, and I have never done anything like this before. I am a writer and a cinephile. That's why I built this program *with* the help of AI. It took a solid week of ruined nerves and endless conversations with massive walls of code, but in the end, I delivered a working version that fully accomplishes my goal. I know the program has a lot of potential and room for new features, and I will be happy to expand it in the future—just definitely not right now.

**Features & Capabilities**

The core purpose of this tool is to split text. Currently, this is an absolute necessity when translating or editing large volumes of text via LLMs, as AI models (especially the free versions) still struggle to maintain long-term context coherently—a limitation that AI models honestly admit themselves.

Once you load your text via the clipboard or the **Open File** button, you will instantly see the total character count and can split the text into workspace tabs as you see fit. The program features three splitting modes:
* **Mode Chars:** Splits text based on a specified character limit.
* **Mode Tabs:** Splits text evenly into a desired number of tabs.
* **SRT-Mode Blocks:** Splits subtitle text strictly by a designated number of SRT blocks (e.g., 50 blocks per tab).

The core engine, conceptualized and hardcoded on day one, features a unique **Smart Splitting Mode**. This ensures that text is sliced cleanly without breaking syntax, sentences, or truncating words. While the program was primarily tailored for subtitles (`.srt` files), I have thoroughly tested it with raw text, prose, and code layout (including HTML)—the tool preserves syntax structural integrity across all formats.

After splitting your file into tabs, you can copy the fragment of any tab, paste it into your AI chat, get the translation, and click **Paste & Replace**. 

If you are processing an SRT file, **I guarantee that the block numbering and timeline chronology will remain completely UNTOUCHED**, even if the AI altered them in its response. The underlying script locks these technical lines, rendering them immune to changes during the Paste & Replace action.

If your AI happens to hallucinate and deletes or adds an extra block, the program will still let you perform the Paste & Replace, but it will instantly flag a warning on the tab and display the discrepancy count. While highlighting the exact faulty lines might be a feature for future updates, for now, you can use the built-in **Compare Mode** (which opens a side-by-side view of the original text and your translation) to easily spot where the AI skipped a line. 

You can work through each tab at your own pace and click **MERGE** at any time to save your progress. You can even merge and export files with incomplete tabs; next time, simply split the file into the same number of tabs and pick up right where you left off.
As a secondary achievement for subtitle editing, I added the ability to copy and paste **only the dialogue text**, stripping the numbers and timestamps entirely. This drastically reduces AI token consumption and saves you money. 

However, there is a catch: the AI might improvise and alter the total line count, preventing the text from mapping back to the tab correctly. You need negotiate with your AI and instruct it strictly not to alter the line order. A solid system prompt may help, but honestly, your main tools here are luck and prayer.
From my own experience, AI models actually handle roughly 10,000 to 15,000 characters per tab quite well (I tested this a lot on Gemini Flash). Although, the models themselves will always defensively ask you for smaller chunks, around 6,000 to 8,000 characters. Personally, I found that SRT-Mode Blocks works best when you set it to 150 blocks per tab. For a standard 45-to-60-minute TV show episode, this is the absolute sweet spot.
When it comes to movies, though, it’s a completely different story, and the numbers vary wildly depending on the pacing. Take these two films as a rough comparison, for example, recent "Obsession" (2026) has 100 mins but the dialogues here is incredibly tight and dense. The subtitle file weighs somewhere around 109,000 characters. While as some "The Substance" 141 mins, but containing a mere 44,000(!) characters in total! (And yes, both numbers are approximate and include all the technical clutter like block numbers and timestamps). So, a quick tip: always look at the status bar at the bottom to check your total character count before deciding how to slice your file.
Below, I’m leaving you with some direct recommendations from AI. It’ll give you the exact prompts needed to stop the AI from messing with your timelines and text lines. It is the most standard, free version that are available to anyone with an internet connection and Google. You can ask your own AI to write you the perfect prompt to work with it. It's a lottery, but it might work in your case.

**Thank you for paying attention to my work. I would be glad to receive feedback, as well as your gratitude and support, if any. Good luck with your use and as few AI hallucinations as possible!**

Gemini Flash Recommendations

If you copy the "Full Layout" (Checkbox Off): Treat the SRT file as a strict visual layout. Tell Gemini that it's dealing with data blocks that cannot be merged.
If you copy "Text Only" (Checkbox On): Since our token-saving mode copies raw paragraphs separated by double newlines, you have to force the AI to respect internal line breaks (like dialogue dashes) while keeping the empty lines intact.


The Golden Prompt for Gemini Flash:

*"You are a professional movie localizer and literary translator. Translate the following text into Ukrainian. Critical Rule 1: This text is formatted for a custom subtitle mapping engine. You must preserve the exact block separation. Every single translated block must be separated by exactly two newlines (\n\n). Critical Rule 2: If a single block contains internal line breaks (for example, character dialogue lines starting with '-'), you must translate them but keep those internal line breaks exactly as they are. Do not merge separate blocks into one, and do not invent your own line breaks. Maintain a strict 1:1 paragraph ratio."*
