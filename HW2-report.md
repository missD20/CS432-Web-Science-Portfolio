HW2 - Ranking Webpages
DIDI KONE-SOW
CS 432, Spring 2026
3/1/2026
--------------------------
Q1
--------------------------
**Step 1: Downloading HTML content**

I navigated to the HW2 directory and used the download_html.py script to download the HTML content
for 500 URIs collected in HW1. The raw HTML files were saved in the raw_html folder inside the HW2
directory. Each file was named using the MD5 hash of the corresponding URI to avoid filename issues
with special characters.
```bash
cd HW2
python3 download_html.py uris_hw1_clean raw_html/
```

(Some HTML files did not produce processed text because they were heavily formatted, contained broken
HTML, or BoilerPy3 could not extract main content.)

<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/792f8a42-d871-4ba7-95fb-a04c83248a13" />

**Step 2: Removing HTML boilerplate**

I then used process_html.py with BoilerPy3 to extract the main text content from each HTML file. The
processed files were saved in the processed_html folder.
```bash
python3 process_html.py raw_html/ processed_html/
```
<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/f7f541a7-e290-4c46-bf10-f16b37cfe414" />

**Result**

```bash
ls processed_html | wc -l
394
```
<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/aa79511c-e6bb-4802-967a-73dc779fc0b0" />

Out of 500 URIs, 394 produced useful text after removing boilerplate. This is slightly fewer than
expected, which is normal due to some webpages being heavily formatted or containing broken HTML that
BoilerPy3 could not process.

**Q1 File Structure**

After running both scripts, the HW2 directory contains the original scripts, the cleaned URI list,
and two folders:

raw_html/ containing downloaded HTML files

processed_html/ containing extracted text files

The structure is shown below:

<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/303cd3d6-f0fb-400d-887f-1649d4c2c0be" />
<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/42afd0a8-ed90-4399-9222-4f0c8155bfc3" />
<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/ff1ba3a7-4bec-4855-996c-c5fa7f151d1b" />

--------------------------
Q2
--------------------------

**Term chosen:** "student" — chosen because it is not a stop word, not overly general, and appears
in at least 10 documents.

**Formulas used:**

**Term Frequency (TF):**

**TF = f(t,d) / |d|**

where *f(t,d)* = number of occurrences of the term in document d, and *|d|* = total number of words
in the document.

**Inverse Document Frequency (IDF):**

**IDF = log2(N / DF)**

where *N = 40,000,000,000* (Google corpus) and *DF = 94,900* (estimated using Google).
(*Note: IDF is an approximation using publicly available corpus estimates; exact value may vary.*)

**IDF = log2(40,000,000,000 / 94,900) ≈ 18.685**

**TF-IDF = TF × IDF**

Below is the data I collected while doing Q2:

<img width="1170" height="2532" alt="image" src="https://github.com/user-attachments/assets/3b118c39-084e-463b-9beb-f823fe895da8" />
<img width="1170" height="2532" alt="image" src="https://github.com/user-attachments/assets/980e0213-881a-442f-ab45-4fd9395e8627" />
<img width="1170" height="2532" alt="image" src="https://github.com/user-attachments/assets/ad08ef6c-09ab-4a88-a90c-6b9c9fb34da8" />
<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/ca5907a6-3a9a-46b7-bd0f-1c0be54dae6b" />

**Method Notes:**

Word counts for each document were obtained using wc -w.

Term occurrences were counted using grep -oi "student" <file> | wc -l.

<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/1eb0e6e0-b87b-4c96-92d0-8fdce377b1ed" />

IDF is constant for all documents.

The table below is sorted in descending order by TF-IDF value to rank documents by relevance to the query
term.

| TF-IDF |   TF  | IDF | URI / Filename |
| ------ | ----- | --- | -------------- |
| 1.495  | 0.080 |  18.685   |   ./0642832fd8b396453b6419d8e63a7189.txt             |
| 0.710  | 0.038 | 18.685    |   ./02fcc7cffb8a27b720034b370e6e67d4.txt             |
| 0.504  | 0.027 |  18.685   |  ./0881d05aff1402c39da8528800f5d641.txt              |
| 0.243  | 0.013 | 18.685    |   ./049e63251f30fd24d37f074a463cc035.txt             |
| 0.206  | 0.011 | 18.685    |   ./009478e2c37d0be2c271847003f3a846.txt             |
| 0.206  | 0.011 | 18.685    |  ./06d81cf259dc054d77ae3682aae09e65.txt              |
| 0.189  | 0.010 |  18.685   |  ./0803ae94a87d9c7f26df92f2cada3d88.txt              |
| 0.075  | 0.004 |  18.685   |  ./0574c6441a54955bd9347ee8d08b1c4d.txt              |
| 0.056  | 0.003 | 18.685    |  ./00f532cab81a2df45bfde3fba3129eae.txt              |
| 0.056  | 0.003 |  18.685   |   ./0139e9a5e6882209231185b3143a5c0a.txt             |

--------------------------
Q3
--------------------------

**Finding Original URIs for PageRank (Q3)**

To find the original URIs corresponding to the processed text files used in Q2:

1. I used the cleaned URI list from HW1 (uris_hw1_clean.txt), which contains all original URLs.

2. For each processed file (named by its MD5 hash), I compared its hash to the hashes of the URIs in
   uris_hw1_clean.txt.

In Bash, I ran a loop like this for each file:
```bash
while read url; do
  if [ "$(echo -n "$url" | md5sum | cut -d ' ' -f1)" = "0642832fd8b396453b6419d8e63a7189" ]; then
    echo "$url"
  fi
done < uris_hw1_clean.txt
```
This printed the original URL(s) for that MD5-hashed file.

I repeated this process for all 10 files from Q2 to obtain their original URIs.

<img width="800" height="852" alt="image" src="https://github.com/user-attachments/assets/4388f14e-ed38-4517-ba8c-42a78620f6a4" />


| Normalized PageRank | Domain / URI |
| ------------------ | ------------ |
| 0.7                | https://online.odu.edu/ |
| 0.7                | https://www.odu.edu/   |
| 0.7                | https://www.odu.edu/   |
| 0.7                | https://www.odu.edu/ |
| 0.7                | https://www.odu.edu/   |
| 0.7                | https://www.odu.edu/   |
| 0.7                | https://www.odu.edu   |
| 0.7                | https://www.odu.edu/   |
| 0.7                | https://www.odu.edu/
| 0.7               | https://www.odu.edu/   |

**Comparison of TF-IDF and PageRank Rankings**

The rankings in Q2 (TF-IDF) and Q3 (PageRank) show different aspects of importance.

**TF-IDF Ranking (Q2):**

Prioritizes documents based on the frequency of the chosen term (“student”) relative to document
length and its rarity across the web. This highlights documents where the term is particularly
significant.

**PageRank Ranking (Q3):**

Measures the overall authority or popularity of the domain, independent of the term. All 10 documents
came from the same domain (odu.edu), so their PageRank scores are identical (normalized 0.7).

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/c335ee32-f919-4437-b040-5159273bf8fd" />


**Observation:**

TF-IDF distinguishes between the documents based on content, while PageRank does not in this case
because all URIs belong to the same domain. This shows that term relevance and domain authority
capture different signals: TF-IDF is content-specific, and PageRank is domain-specific.

--------------------------
Q4
--------------------------

**Kendall Tau_b Score**

**TF-IDF ranking (Q2):** varied values from 1.495 → 0.056

**PageRank ranking (Q3):** all values identical at 0.7

<img width="800" height="856" alt="image" src="https://github.com/user-attachments/assets/6f1ad5e1-f0d9-4ae0-b7ea-0977d284f24f" />

Since all PageRank values are the same, there are no meaningful pairwise comparisons, so the Tau_b
score is undefined. This is why the function returns nan.

--------------------------
Q5
--------------------------

**Discussion:**

After reviewing the processed_html files, I didn’t find any particularly interesting words that stood
out in general. Most frequent words were common English words (the, and, to, etc.). However, I did
notice a few proper nouns like Brock and Batten, which could be of interest depending on context,
possibly referring to names or locations in the texts.

1. I listed all words from inverted_index.txt along with their counts to see the most frequent ones:

```bash
cut -f1 inverted_index.txt | sort | uniq -c | sort -nr | head -20
```

2. I created a stopwords.txt file with common words like “the”, “and”, “to”, etc., so I could ignore them.

<img width="800" height="856" alt="image" src="https://github.com/user-attachments/assets/565c51f4-22c0-48f9-8cc0-39f8d5639a66" />

3. I filtered the inverted index to remove the stopwords, creating filtered_index.txt.

4. I looked for words with moderate frequency (not too common, not too rare) using:
```bash
awk '$1 >=5 && $1 <=50' <(cut -f1 filtered_index.txt | sort | uniq -c | sort -nr)
```
<img width="800" height="856" alt="image" src="https://github.com/user-attachments/assets/f33b496f-b563-418b-b7b3-4ab767746453" />

5. I reviewed the resulting list to spot proper nouns or potentially meaningful words, like Brock and
   Batten.
   <img width="800" height="191" alt="image" src="https://github.com/user-attachments/assets/86482532-1b0f-420c-9cc2-8cba9e94f404" />
   <img width="800" height="191" alt="image" src="https://github.com/user-attachments/assets/0aa1f15b-53eb-40ca-9ee7-4e4fec17882a" />
