# Quran Words Dataset · بيانات مفردات القرآن

3,746 words from all 114 surahs of the Quran, each in its verse with a short Arabic meaning, three wrong answers for a quiz question, and, for 930 words, a picture. It is the data behind the free iPhone and iPad app [مفردات القرآن (Quran Words)](https://cs42.org/apps/quranwords/).

<p>
<img src="images/scenes/barzakh.jpg" width="32%" alt="Fresh and salt water meeting without mixing">
<img src="images/scenes/adiyat.jpg" width="32%" alt="Horses running at dawn">
<img src="images/scenes/kahf.jpg" width="32%" alt="The cave with the sun passing by its mouth">
</p>

[العربية في الأسفل](#بالعربية)

## Sources and contact

The content was taken from official and recognised sources:

- **Verse text:** [Tanzil Project](https://tanzil.net), Simple text, version 1.1.
- **Meanings:** shortened from التفسير الميسر (King Fahd Glorious Qur'an Printing Complex), with تفسير السعدي and تفسير البغوي, read through the Ayat project of King Saud University. Where these books differ, `other_views` gives the other view and names its book.
- **Photos:** Wikimedia Commons, credited one by one in [ATTRIBUTION.md](ATTRIBUTION.md).

**If you find a mistake or have any concern about the content, please contact us at [hello@cs42.org](mailto:hello@cs42.org)** or open an issue here.

This is a learning aid. The meanings are short forms and do not replace the books of tafsir. The scenes are approximate drawings, and they never show God, prophets or people. Scenes about things of the hereafter show only the ordinary thing we know in this world.

## Files

| File | What it holds |
|---|---|
| `data/words.json`, `data/words.csv` | One entry per word: the word, its verse, its meaning and the wrong answers |
| `data/pictures.json`, `data/pictures.csv` | One entry per picture: title, note, the words it explains, author and licence |
| `images/scenes/` | 342 drawn scenes, 1200 × 800 |
| `images/drawings/` | 39 simple drawings, 900 × 600 (a few are used under two titles) |
| `images/photos/` | 33 photos, 900 × 600 |
| `data/TANZIL_NOTICE.txt` | The notice that must stay with the verse text |

### `words`

| Field | Meaning |
|---|---|
| `id` | Number of the word, stable between versions |
| `word`, `word_plain` | The word with and without vowel marks |
| `meaning` | The right answer |
| `wrong_answers` | Three wrong answers (in the CSV: `wrong_answer_1` to `wrong_answer_3`) |
| `difficulty` | 1 (easy) to 5 (hard), our own estimate |
| `surah`, `surah_name`, `ayah`, `juz`, `page` | Where the word is; pages are those of the Madani mushaf |
| `verse` | The whole verse. The basmala that opens a surah is left out, except in al-Fatiha |
| `word_index` | Position of the word in the verse, counting from 0 after splitting at spaces |
| `other_views` | What another tafsir book says, where they differ; otherwise empty |
| `picture` | `key` of its picture in `pictures`; otherwise empty |

### Example

```python
import json, random

words = json.load(open("data/words.json", encoding="utf-8"))
pictures = {p["key"]: p for p in json.load(open("data/pictures.json", encoding="utf-8"))}

q = random.choice(words)
print(q["verse"], "\n", q["word"], "?")
print(random.sample([q["meaning"], *q["wrong_answers"]], 4))
if q["picture"]:
    print(pictures[q["picture"]]["file"])
```

## Licence

Our own work is free for anyone to use, for any purpose, with no permission and no credit needed ([CC0 1.0](LICENSE)). That covers the choice of words, the wording of the meanings and notes, the wrong answers, the difficulty levels, and all our drawings and scenes.

Two parts belong to others and keep their own terms. See [LICENSES.md](LICENSES.md):

- **The verse text** is CC BY 3.0 from the Tanzil Project. Copy it exactly, never change it, name Tanzil as the source and link to [tanzil.net](https://tanzil.net).
- **The 33 photos** each keep the licence listed in [ATTRIBUTION.md](ATTRIBUTION.md).

---

<div dir="rtl">

## بالعربية

بيانات 3746 كلمة من سور القرآن كلها، وعددها 114 سورة. لكل كلمة آيتها ومعنى مختصر وثلاث إجابات خاطئة لسؤال اختبار، ومع 930 كلمة صورة توضّح معناها. وهي بيانات تطبيق [مفردات القرآن](https://cs42.org/apps/quranwords/) المجاني.

### المصادر والتواصل

أُخذ هذا المحتوى من مصادر رسمية ومعتمدة:

- **نص الآيات:** [مشروع تنزيل](https://tanzil.net).
- **المعاني:** مختصرة من التفسير الميسر (مجمع الملك فهد لطباعة المصحف الشريف) وتفسيري السعدي والبغوي، عبر مشروع «آيات» بجامعة الملك سعود. وحين تختلف هذه الكتب يُذكر القول الآخر مع اسم كتابه.
- **الصور الفوتوغرافية:** من ويكيميديا كومنز، وأسماء مصوّريها ورخصها في ملف [ATTRIBUTION.md](ATTRIBUTION.md).

**إن وجدت خطأ أو كانت لديك أي ملاحظة على المحتوى، فتواصل معنا على [hello@cs42.org](mailto:hello@cs42.org).**

هذه البيانات للتعلّم، والمعاني فيها مختصرة لا تغني عن كتب التفسير. والمشاهد رسوم تقريبية، وما ورد منها في وصف الآخرة فهو رسم لما نعرفه في الدنيا للتوضيح فقط.

### الترخيص

عملنا متاح للجميع لأي غرض، دون إذن ودون اشتراط ذكر المصدر (CC0). ويشمل ذلك اختيار الكلمات وصياغة المعاني والملاحظات والإجابات الخاطئة ودرجات الصعوبة والرسوم والمشاهد. ويبقى لجزأين ترخيصهما الأصلي:

- **نص الآيات** من مشروع تنزيل برخصة CC BY 3.0: يُنقل كما هو دون أي تغيير، مع ذكر المصدر ورابطه.
- **الصور الفوتوغرافية** وعددها 33 صورة، ولكل صورة رخصتها.

</div>
