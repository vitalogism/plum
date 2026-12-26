# Plum's open data

The share-alike data in the Plum app, free to copy, change and share under its own licences.

| File | What it is | Licence |
|---|---|---|
| [strokes.tsv.gz](strokes.tsv.gz) | How 3,520 characters are written: each stroke's outline and centre line, in order | [Arphic Public License](ARPHICPL.TXT) |
| [cedict.tsv.gz](cedict.tsv.gz) | A Chinese–English dictionary of 122,673 words | [CC BY-SA 4.0](CC-BY-SA-4.0.txt) |
| [card-meanings.tsv.gz](card-meanings.tsv.gz) | The cards' meanings, 15,402 senses | [CC BY-SA 4.0](CC-BY-SA-4.0.txt) |
| [example-sentences.tsv.gz](example-sentences.tsv.gz) | 27,502 example sentences with their English | [CC BY-SA 4.0](CC-BY-SA-4.0.txt) |

All are UTF-8 text compressed with gzip. Lines that start with # say where the file came from and how and when it was changed.

## Stroke data

One character on each line, in three columns separated by tabs: the character, its outlines and its centre lines. Strokes are separated by |. Coordinates are whole numbers in a square of 1,024 units, with y pointing down. An outline is an SVG path; a centre line is pairs of x and y.

- **Sources:** [animCJK](https://github.com/parsimonhi/animCJK) by FM&SH, for 2,134 characters in Taiwan's stroke order, and [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) by Shaunak Kishore, for 1,386 in mainland stroke order, put in Taiwan's order where Plum knows it differs. Both are made from Arphic Technology's Kai fonts, © 1999 Arphic Technology Co., Ltd.
- **Changes, 31 October 2026:** kept only these characters, flipped the y axis, rounded the coordinates and rewrote the files as tab-separated lines.
- **Changes, 23 December 2026:** added the notice of changes inside the file, and 30 more characters from Make Me a Hanzi.
- **Changes, 24 December 2026:** a newer animCJK, which makes 3,517 characters; in 146 of Make Me a Hanzi's characters, the mainland grass, walk and mound parts replaced with animCJK's Taiwan ones, scaled to fit; and the strokes of 211 characters put in Taiwan's order. Later the same day, in 40 more characters, a part Make Me a Hanzi draws in its mainland shape (叟 垂 鬼 肅 巨 象 and others) replaced with animCJK's Taiwan one, scaled to fit, so 216 characters now have their strokes in Taiwan's order.
- **Changes, 25 December 2026:** added 煞 (`U+715E`), 刈 (`U+5208`) and 糬 (`U+7CEC`) from Make Me a Hanzi for new cards, bringing the total to 3,520 characters.

## Dictionary

One word on each line, in four columns separated by tabs: Traditional, Simplified (empty if it's the same), pinyin and meaning.

- **Source:** [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cedict), by its community of contributors (original CEDICT project: Paul Denisowski), the export of 30 October 2026.
- **Changes, 30 October 2026:** pinyin numbers became tone marks; one entry for each Traditional word; at most four meanings; classifiers removed; only words with Chinese characters kept.

## Card meanings

One sense on each line, in three columns separated by tabs: Traditional, pinyin and meaning, in character order.

- **Source:** [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cedict), the export of 3 November 2026.
- **Changes, November and December 2026:** shorter meanings, one for each sense and reading; Traditional characters; Taiwan's readings.
- **Left out:** meanings written for Plum, and 494 cards whose meaning matches a word list that has no licence.

## Example sentences

One sentence on each line, in four columns separated by tabs: the word, its pinyin in that sense, the sentence and its English. They were written for Plum with AI, and a teacher hasn't checked them.

These files come without any warranty. The makers of the sources don't endorse Plum.
