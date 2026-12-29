# Awesome Tarot [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tarot card data, APIs, open-source apps, public-domain card art, historical texts, reading tools and communities.

Tarot is a 78-card deck: 22 Major Arcana cards and 56 Minor Arcana cards in four suits. This list collects what developers need to build with it (datasets, APIs, libraries, card images with clear licences) and what readers and students use (card meanings, free reading tools, historical texts and forums), plus related divination systems such as the I Ching, numerology and runes.

Tarot is used today mainly for reflection, journaling, creative prompts and entertainment. Nothing on this list can predict the future, and no reading should replace advice from a doctor, lawyer or financial professional.

## Contents

- [Card Data and Datasets](#card-data-and-datasets)
- [APIs](#apis)
- [Libraries, Packages and Widgets](#libraries-packages-and-widgets)
- [Open-Source Apps](#open-source-apps)
- [Public-Domain Card Art](#public-domain-card-art)
- [Card Meanings and Learning](#card-meanings-and-learning)
- [Free Reading Tools](#free-reading-tools)
- [History and Historical Texts](#history-and-historical-texts)
- [Related Divination](#related-divination)
  - [I Ching](#i-ching)
  - [Numerology and Angel Numbers](#numerology-and-angel-numbers)
  - [Astrology and Chinese Zodiac](#astrology-and-chinese-zodiac)
  - [Cartomancy and Oracle Cards](#cartomancy-and-oracle-cards)
  - [Runes](#runes)
- [Communities](#communities)

---

## Card Data and Datasets

Structured card data you can load into an app, a spreadsheet or a model.

- [Taro's Tarot Card Data](https://tarostarot.com/tarot-card-data) - All 78 cards as JSON or CSV: names, numbers, suits, eight keywords each, upright and reversed meanings, yes or no answers, elements and astrology, with a public-domain image of each card. CC BY 4.0, also on [GitHub](https://github.com/TaroSchenker/tarot-card-data) and [Hugging Face](https://huggingface.co/datasets/tarostarot/tarot-card-data).
- [What People Ask Tarot](https://tarostarot.com/what-people-ask-tarot) - Open dataset of 34,212 saved tarot reading questions categorised by topic and spread, with methodology and downloadable CSV under CC BY 4.0.
- [corpora: tarot_interpretations.json](https://github.com/dariusk/corpora/blob/master/data/divination/tarot_interpretations.json) - The 78 cards with keywords, fortune-telling lines and light and shadow meanings, from Mark McElroy's A Guide to Tarot Meanings. Part of Darius Kazemi's collection of small corpora for bots and generative projects.
- [tarot-json](https://github.com/metabismuth/tarot-json) - JSON list of the 78 cards (name, number, arcana, suit) with matching 350 x 600 pixel scans of the Rider-Waite-Smith deck. MIT licence.
- [Arcana Land Specifications](https://github.com/arcanaland/specifications) - Open specifications for digital tarot decks (card identifiers, a TOML manifest, image formats) and for card meanings and correspondences. CC BY 4.0.
- [Dendory/tarot](https://huggingface.co/datasets/Dendory/tarot) - 5,770 three-card readings generated with ChatGPT, as a CSV for training small language models, with the scripts used to make and train on it. MIT licence.
- [Unicode Playing Cards chart](https://www.unicode.org/charts/PDF/U1F0A0.pdf) - Official code chart for the Playing Cards block, which includes the Fool and the 21 tarot trumps (U+1F0E0 to U+1F0F5) and a knight for each suit.

## APIs

HTTP APIs that return card data as JSON.

- [Taro's Tarot Card API](https://tarostarot.com/tarot-card-data#api) - Free GET endpoints with no key: all cards filtered by arcana, suit, element or yes or no answer, one card by id, or a random card upright or reversed. Answers requests from any website; the OpenAPI description is in the GitHub repository. Also offers a hosted Streamable HTTP MCP server (`https://tarostarot.com/api/tarot-card-data/mcp`) and zero-dependency local stdio MCP server (`node mcp/server.mjs`).
- [Tarot Card API](https://github.com/ekelen/tarot-api) - REST API (JavaScript) with meanings parsed from Waite's The Pictorial Key to the Tarot, hosted at tarotapi.dev with an OpenAPI 3 description. Last code change in 2023; the hosted API still answers.
- [Tarot API](https://github.com/LindseyB/tarot-api) - Small Ruby API hosted at tarot-api.com that returns every card, or one card by suit and rank, with upright and reversed keywords, element and signs. MIT licence.
- [tarotcardapi](https://github.com/krates98/tarotcardapi) - Node.js and Express API to run on your own server, with a random-card endpoint, a written description for each card and card images.

## Libraries, Packages and Widgets

Code you can add to a project.

- [tarot-card-data](https://www.npmjs.com/package/tarot-card-data) - Taro's Tarot card data as an npm package, also published on [PyPI](https://pypi.org/project/tarot-card-data/). CC BY 4.0.
- [Taro's Tarot Daily Card Embed](https://tarostarot.com/tarot-card-data#daily-card-embed) - A div and one script tag that show the tarot card of the day on any website, with its image, name and upright meaning. Changes at midnight UTC; no cookies or tracking.
- [Tarot.js](https://github.com/MarketingPipeline/Tarot.js) - JavaScript library for building decks, shuffling and drawing cards, defining custom spreads and running readings, with a [live demo](https://marketingpipeline.github.io/Tarot.js/). MIT licence.
- [tarot-deck](https://github.com/byronhulcher/tarot-deck) - Small npm package from 2017 that wraps the corpora tarot interpretations, with lookups by suit and rank.
- [Arcanite](https://github.com/katelouie/arcanite) - Python reading engine that assembles written card meanings for 11 spread layouts and can pass them to Claude, OpenAI or a local Ollama model for a narrative reading. On PyPI, MIT licence.
- [nonebot_plugin_tarot](https://github.com/MinatoAquaCrews/nonebot_plugin_tarot) - Tarot plugin (Python) for the NoneBot2 chat bot framework. Documentation in Chinese.

## Open-Source Apps

Tarot apps whose source code you can read, run and change.

- [Tarot Canvas](https://github.com/arcanaland/tarot-canvas) - Linux desktop app (Python) for browsing tarot decks and arranging cards on a canvas, using the Arcana Land deck format. Installs from [Flathub](https://flathub.org/en/apps/land.arcana.TarotCanvas).
- [ascii-tarot](https://github.com/lawreka/ascii-tarot) - Command-line tarot (JavaScript, on npm) with a full ASCII-art deck: one card, three cards or a Celtic Cross, with reversed cards.
- [TAROTUI](https://github.com/omararafah50/tarotui) - Terminal tarot app (Python) that writes readings with a local model run through Ollama.
- [Tarot-Reading](https://github.com/evoluteur/tarot-reading) - Browser app (JavaScript) that lays out a ten-card Celtic Cross with the Rider-Waite-Smith deck, dealt for you or entered from a reading done with a physical deck. [Live demo](https://evoluteur.github.io/tarot-reading/).
- [Tarot Pictorial Key](https://github.com/searge/tarot) - Card reference in English and Ukrainian built only with XML and XSLT, made as a project for learning those technologies.
- [flutter-tarot-card](https://github.com/lambiengcode/flutter-tarot-card) - Flutter (Dart) mobile app that draws random tarot cards, in English and Vietnamese. MIT licence.
- [Zhifou Fortune](https://github.com/moka992/zhifou-fortune) - Offline Android app (Kotlin) for I Ching, Rider-Waite tarot and the Chinese calendar, with optional AI readings using your own API key. Interface mainly in Simplified Chinese.
- [chatgpt-tarot-divination](https://github.com/dreamhunter2333/chatgpt-tarot-divination) - Self-hosted web app (TypeScript) that sends tarot and Chinese divination questions to a language model and keeps a reading history. Interface in Chinese, MIT licence.

## Public-Domain Card Art

Scans of historical decks whose artwork is out of copyright. Check each source's licence notes before use: some recoloured modern editions of the same decks are still under copyright.

- [Taro's Tarot Card Images](https://tarostarot.com/tarot-card-data#card-images) - ZIP of 78 WebP images (300 x 527 pixels) of the 1909 Rider-Waite-Smith deck, made from Holly Voley's scans with an added black frame. Public domain, no credit needed.
- [Wikimedia Commons: Rider-Waite-Smith deck (TaionWC)](https://commons.wikimedia.org/wiki/Category:Rider-Waite-Smith_tarot_deck_%28TaionWC%29) - 78 high-resolution scans of the "Pam-A" printing of the Rider-Waite-Smith deck, uploaded as one set.
- [Wikimedia Commons: Rider-Waite deck (Roses & Lilies)](https://commons.wikimedia.org/wiki/Category:Rider-Waite_tarot_deck_%28Roses_%26_Lilies%29) - Images of the original "Roses & Lilies" edition of the deck published by Rider in 1909.
- [Sacred Texts Tarot Card Cross-reference](https://sacred-texts.com/tarot/xr/index.htm) - The 78 cards side by side with the Rider-Waite-Smith images used in the archive's tarot books.
- [Steve-P: Rider-Waite-Smith tarot](https://steve-p.org/cards/RWSa.html) - Card-by-card scans of a Rider-Waite-Smith deck from a private playing-card collection, with notes on Waite and Pamela Colman Smith.
- [data.totl.net tarot images](https://data.totl.net/tarot-rwcs-images/) - Directory of Rider-Waite-Smith card images in upright, reversed and horizontal versions; the source of tarot-json's scans.
- [Wikimedia Commons: Tarot de Marseille, Jean Dodal](https://commons.wikimedia.org/wiki/Category:Tarot_de_Marseille_-_Jean_Dodal) - Scans of Jean Dodal's Tarot de Marseille, printed in Lyon in the early 18th century.
- [Wikimedia Commons: Tarot de Marseille, Nicolas Conver 1760](https://commons.wikimedia.org/wiki/Category:Tarot_de_Marseille_-_Nicolas_Conver_1760) - Scans of Nicolas Conver's 1760 Tarot de Marseille.
- [Wikimedia Commons: Visconti-Sforza tarot deck](https://commons.wikimedia.org/wiki/Category:Visconti-Sforza_tarot_deck) - Hand-painted 15th-century cards made for the rulers of Milan, with separate sets for the Pierpont Morgan-Bergamo and Cary-Yale decks.
- [Morgan Library: Visconti-Sforza Tarot Cards](https://www.themorgan.org/collection/tarot-cards) - The Morgan Library & Museum's 35 cards from the 15th-century Visconti-Sforza deck, each viewable online.
- [Wikimedia Commons: Sola-Busca tarot deck](https://commons.wikimedia.org/wiki/Category:Sola-Busca_tarot_deck) - Scans of the Sola-Busca deck, an engraved Italian tarot from the late 15th century.
- [TarotCards](https://github.com/mixvlad/TarotCards) - Public-domain decks (Rider-Waite, Sola Busca, Tarot de Marseille and more) in full-resolution and 720 pixel versions, with Python scripts for resizing and making animated GIFs.
- [Arcana Land Reference Decks](https://github.com/arcanaland/reference-decks) - Decks packaged to the Arcana Land deck specification, including a public-domain Rider-Waite-Smith release; the other decks carry Creative Commons or MIT licences.
- [1920 Rider-Waite Tarot (Hugging Face)](https://huggingface.co/datasets/multimodalart/1920-raider-waite-tarot-public-domain) - 78 Rider-Waite-Smith card scans, each with a text caption, in Hugging Face image-folder format.

## Card Meanings and Learning

References for what each card means and ways to learn them.

- [Taro's Tarot Card Meanings](https://tarostarot.com/tarot-card-meanings) - Searchable guide to all 78 cards with upright, reversed, love, career and yes or no meanings. Separate guides cover [yes or no](https://tarostarot.com/tarot-yes-no-meanings), [reversed](https://tarostarot.com/tarot-reversed-meanings) and [love](https://tarostarot.com/tarot-love-meanings) meanings for every card.
- [Taro's Tarot Card Combinations](https://tarostarot.com/tarot-card-combinations) - A page for each of the 3,003 two-card pairings, with meanings for love, career and spiritual readings, searchable by card name.
- [Taro's Tarot Spreads](https://tarostarot.com/spreads) - 22 or more spread layouts for love, career, decisions and other questions, with a [guide to the types of spread](https://tarostarot.com/types-of-tarot-spreads).
- [Taro's Tarot Practice](https://tarostarot.com/practice) - Free flashcards, a name-that-card quiz, a meaning-match quiz and a memory game for learning all 78 cards.
- [How to Read Tarot Cards](https://tarostarot.com/how-to-read-tarot-cards) - Taro's Tarot beginner guide to deck structure, card meanings, spreads, reversed cards and intuition, with a sample reading worked through.
- [Learning the Tarot](https://www.learntarot.com/) - Joan Bunning's free online course, with lessons that start from the basics and a description of every card.
- [Biddy Tarot Card Meanings](https://www.biddytarot.com/tarot-card-meanings/) - Card-by-card meanings from a commercial tarot education site that also sells courses and books.
- [Labyrinthos Card Meanings List](https://labyrinthos.co/blogs/tarot-card-meanings-list) - All 78 cards by suit with short keywords, element and zodiac sign, from a publisher of tarot decks and apps.
- [Aeclectic Tarot](https://www.aeclectic.net/tarot/) - Reviews of tarot and oracle decks with sample card images, online since 1996, plus card meanings and courses.

## Free Reading Tools

Browser tools for drawing cards and getting a reading. Clone sites that copy each other's meanings are not listed.

- [Taro's Tarot Free Reading](https://tarostarot.com/) - Readings for a question you type, with [one-card](https://tarostarot.com/one-card-tarot), [three-card](https://tarostarot.com/three-card-reading), [Celtic Cross](https://tarostarot.com/celtic-cross-reading) and other spreads, and an interpretation written for that question. New visitors get three readings without an account; a free account then gives up to three a day, and paid plans raise the limit.
- [Tarot Card of the Day](https://tarostarot.com/tarot-card-of-the-day) - One card a day from Taro's Tarot with its meaning. No signup.
- [Tarot Card Generator](https://tarostarot.com/tarot-card-generator) - Draws 1, 3 or 10 random cards from the 78-card deck, with reversals and meanings. No signup.
- [Yes or No Oracle](https://tarostarot.com/yes-no-oracle) - Draws a card for a yes or no question and gives the answer with the card's meaning and the reason for it. Free, no account.
- [Pendulum Yes or No](https://tarostarot.com/yes-no-pendulum) - An on-screen pendulum that swings to yes or no for a question you type, with an interpretation.
- [Yes or No Tools](https://tarostarot.com/yes-or-no) - Taro's Tarot page that lets you choose a coin flip, a yes, no or maybe wheel, an 8-ball or the oracle. No signup.
- [Tarot Combination Calculator](https://tarostarot.com/tarot-combination-calculator) - Pick two or three cards to see their combined meaning for energy, love, work and yes or no, with a link to each pairing's full page.
- [Tarot Birth Card Calculator](https://tarostarot.com/tarot-birth-card-calculator) - Finds your Major Arcana birth cards (personality card and soul card) from your birthday.
- [What Tarot Card Are You?](https://tarostarot.com/what-tarot-card-are-you) - Eight-question quiz that matches your personality with a Major Arcana card.
- [Tarot Chat](https://tarostarot.com/tarot-chat) - Taro's Tarot text chat about a question, with cards drawn during the conversation and a choice of six reader voices. Free to start; longer use needs a paid plan.
- [Starhall Tarot](https://starhalltarot.com) - Bilingual (English and Traditional Chinese) 1909 Rider-Waite-Smith tarot platform with instant yes or no draws, a 3,003-pair card combination calculator, a 2027 birth-card calculator, and a zero-auth Streamable HTTP MCP server. Free first reading without an account and three free daily readings with a free account; an optional paid tier is currently on waitlist.

## History and Historical Texts

Where tarot came from, and the books that shaped how it is read.

- [Taro's Tarot Encyclopedia](https://tarostarot.com/learn) - Long-form articles with citations on the Celtic Cross and three-card spreads, reversed cards, online tarot reading and the modern tarot revival. A separate page covers [tarot and the Kabbalah](https://tarostarot.com/kabbalah).
- [The Pictorial Key to the Tarot](https://sacred-texts.com/tarot/pkt/index.htm) - A. E. Waite's guide to the Rider-Waite-Smith deck, on card symbolism, divinatory meanings and methods of reading, with the card images. Full text on Sacred Texts.
- [The Illustrated Key to the Tarot](https://www.gutenberg.org/ebooks/43548) - Waite's text in a later edition, as a free Project Gutenberg ebook.
- [The Tarot of the Bohemians](https://sacred-texts.com/tarot/tob/index.htm) - Papus's book on tarot and its links to numerology, astrology and cartomancy, in A. P. Morton's English translation.
- [The Tarot by S. L. MacGregor Mathers](https://sacred-texts.com/tarot/mathers/index.htm) - Mathers's short 1888 book on the cards' meanings, their use in fortune-telling and how the card game is played.
- [Perspectives on the History of Tarot](https://www.wopc.co.uk/tarot/perspectives-on-the-history-of-tarot) - The World of Playing Cards' account of tarot's start as a 15th-century Italian card game and its later spiritual use.
- [Tarot History](https://www.tarothistory.com/) - Short articles and a timeline on how a 15th-century Italian card game became a tool for divination, from the team behind the Tarot History Forum.
- [International Playing-Card Society](https://www.i-p-c-s.org/) - Society founded in 1972 to share research on the history of playing cards, tarot included.
- [Wikipedia: Tarot](https://en.wikipedia.org/wiki/Tarot) - Overview of tarot as a card game and as a divination tool, with links to articles on individual decks.

## Related Divination

Other divination systems that tarot readers and tarot apps often cover.

### I Ching

- [Taro's Tarot I Ching Reading](https://tarostarot.com/i-ching-reading) - Casts three coins six times online and shows your hexagram with moving lines, the relating hexagram and the Judgment and Image texts. No signup; also a [love reading](https://tarostarot.com/love-i-ching).
- [Taro's Tarot I Ching Hexagrams](https://tarostarot.com/i-ching-hexagrams) - All 64 hexagrams of the Book of Changes with Judgment, Image, love and career readings and all six moving lines.
- [I Ching (Sacred Texts)](https://sacred-texts.com/ich/index.htm) - James Legge's English translation of the Book of Changes, with the hexagram texts and notes.
- [Unicode Yijing Hexagram Symbols chart](https://www.unicode.org/charts/PDF/U4DC0.pdf) - Official code chart for the 64 hexagram characters (U+4DC0 to U+4DFF).
- [ichingshifa](https://github.com/kentang2017/ichingshifa) - Python package for yarrow-stalk I Ching divination with Najia interpretation and Chinese calendar support. Documentation in Chinese and English, MIT licence.
- [i-ching](https://github.com/strobus/i-ching) - Node.js library for consulting the I Ching and working with hexagrams, including as a graph of changes. MIT licence.
- [iching](https://github.com/Velfi/i-ching) - Rust library and command-line app for I Ching divination, inspired by the Unix ching program.
- [ching](https://github.com/floren/ching) - The I Ching program from 4.4BSD Unix, repackaged to build on modern Linux.
- [hexagram-encode](https://github.com/qntm/hexagram-encode) - Encodes binary data as a string of I Ching hexagram characters and back, in the way Base64 does. MIT licence.

### Numerology and Angel Numbers

- [Taro's Tarot Numerology Calculator](https://tarostarot.com/numerology-calculator) - Life Path, Destiny, Soul Urge and Personality numbers from a name and birth date, using the Pythagorean system. Also a [life path number calculator](https://tarostarot.com/life-path-number-calculator).
- [Taro's Tarot Numerology Meanings](https://tarostarot.com/numerology) - Meanings of the numbers 1 to 9, master numbers 11, 22 and 33, and karmic debt numbers 13, 14, 16 and 19.
- [Taro's Tarot Angel Numbers](https://tarostarot.com/angel-numbers) - Meanings of repeating numbers such as 111, 444 and 777 for love and work, plus [mirror hours](https://tarostarot.com/mirror-hours) from 00:00 to 23:23.
- [Taro's Tarot Angel Number Calculator](https://tarostarot.com/angel-number-calculator) - Finds a number from your birth date and name, and looks up sequences you keep seeing.
- [Motivational Numerology](https://github.com/evoluteur/motivational-numerology) - Open-source web page (HTML and JavaScript, AGPL) that calculates numerology numbers from a name and birth date, with short interpretations by numerologist Sally Faubion. [Live page](https://evoluteur.github.io/motivational-numerology/).

### Astrology and Chinese Zodiac

- [Taro's Tarot Chinese Zodiac Compatibility](https://tarostarot.com/chinese-zodiac-compatibility) - Checks the compatibility of two Chinese zodiac animal signs. A [Chinese zodiac calculator](https://tarostarot.com/chinese-zodiac-calculator) finds your sign from your birth year.
- [Taro's Tarot Sun-Moon Combinations](https://tarostarot.com/sun-moon) - 144 profiles, one for each pairing of Sun sign and Moon sign.
- [Girlstrology](https://girlstrology.com/) - Seven free Western relationship-astrology calculators, including [synastry](https://girlstrology.com/synastry-chart-calculator), [Venus sign](https://girlstrology.com/venus-sign-calculator), [7th house](https://girlstrology.com/7th-house-calculator), [Juno](https://girlstrology.com/juno-sign-calculator), and [composite charts](https://girlstrology.com/composite-chart-calculator), plus placement guides, for reflection and entertainment. No signup; the synastry calculator works without a partner's birth time, and longer personalised reports are optional and paid.

### Cartomancy and Oracle Cards

- [Taro's Tarot Cartomancy](https://tarostarot.com/cartomancy) - Three-card reading with ordinary playing cards, meanings for all 52 cards (suit, love, work, yes or no) and a playing-card birth card. No signup.
- [Taro's Tarot Spirit Animal Oracle](https://tarostarot.com/spirit-animal-oracle) - Oracle reading from 45 spirit animal cards, one card free or a three-card spread, with a [guide to all 45 animals](https://tarostarot.com/spirit-animal-guide).
- [Taro's Tarot Oracle Card Reading](https://tarostarot.com/oracle-reading) - One card or a three-card Situation, Challenge and Advice spread from a 32-card oracle deck, with [card meanings](https://tarostarot.com/oracle-card-meanings). Meanings need no signup.
- [Fortune-Telling by Cards](https://sacred-texts.com/tarot/ftc/index.htm) - P. R. S. Foli's book of fortune-telling methods and spreads with playing cards, ending with two chapters on tarot.
- [Wikipedia: Cartomancy](https://en.wikipedia.org/wiki/Cartomancy) - Overview of fortune-telling with playing cards and tarot cards, its history and common methods.

### Runes

- [Taro's Tarot Rune Reading](https://tarostarot.com/rune-reading) - Three-rune Elder Futhark cast online with full meanings, reversals and a yes or no mode, plus a [guide to all 24 runes](https://tarostarot.com/rune-meanings). No signup.
- [Unicode Runic chart](https://www.unicode.org/charts/PDF/U16A0.pdf) - Official code chart for the Runic block (U+16A0 to U+16FF), which includes the Elder Futhark letters.

## Communities

Places to ask questions, compare decks and discuss history.

- [r/tarot](https://www.reddit.com/r/tarot/) - Reddit community for tarot discussion, card meanings and decks.
- [TarotForum.net](https://tarotforum.net/) - Archive of the Aeclectic Tarot Forum, with years of threads on reading and using tarot cards.
- [Tarot History Forum](https://forum.tarothistory.com/) - Forum on the history of tarot cards, open since 2008, where references and sources are expected.
- [r/iching](https://www.reddit.com/r/iching/) - Reddit community for I Ching readings, translations and questions.
- [r/Divination](https://www.reddit.com/r/Divination/) - Reddit community for all forms of divination.

---

## Contributing

Contributions welcome. Read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
