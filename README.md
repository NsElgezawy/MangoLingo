# MangoTranslate

**AI-Powered Visual Translation and Arabic Localization**

MangoTranslate is an AI-driven visual translation project designed to localize manga, comics, and other layout-rich visual content into Arabic while preserving the original artwork, page structure, and narrative context.

The project combines computer vision, optical character recognition (OCR), and language models to explore an end-to-end approach to visual translation, starting with Japanese manga.

## Motivation

Translating visual content involves more than converting text between languages. Traditional OCR and translation systems may overlook reading order, visual context, character-specific dialogue, and the relationship between text and artwork.

MangoTranslate aims to address these challenges by treating each page as a structured visual narrative rather than a collection of isolated text regions.

## Project Objectives

- Detect panels, dialogue regions, and other relevant visual elements.
- Extract source text while respecting the original reading order.
- Generate context-aware Arabic translations with consistent terminology and character voice.
- Remove source text and reconstruct the underlying artwork where necessary.
- Render Arabic text with appropriate right-to-left formatting while preserving the page layout.
- Evaluate translation quality, visual fidelity, and processing efficiency.

## Proposed Workflow

1. **Visual Understanding:** Analyze the page layout and identify relevant text regions.
2. **Text Recognition:** Extract and organize the source text.
3. **Contextual Translation:** Translate dialogue using narrative context and terminology.
4. **Image Restoration:** Remove original text and restore affected regions.
5. **Arabic Typesetting:** Integrate translated text into the original visual layout.
6. **Quality Evaluation:** Assess the translated page for linguistic and visual consistency.

## Research and Development

The initial research phase focuses on the Manga109 dataset, exploratory data analysis, and evaluating alternative approaches to visual understanding and translation.

Future development will explore persistent character memory, improved image restoration, and support for additional visual content types, including manhwa, comics, and layout-rich documents.

## Project Status

MangoTranslate is currently in the research and early development stage. The proposed capabilities are development objectives, not completed features.

## Dataset

The project uses [Manga109](https://www.manga109.org/) for initial research and experimentation. Dataset access and usage are subject to its respective license and access conditions.

## Contributing

Contributions and research discussions are welcome as the project evolves.
