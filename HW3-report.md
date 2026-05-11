# HW3 – Web Archiving, Part 1

## Q1. Get TimeMaps for Each URI

For this assignment, I used **MemGator** to obtain TimeMaps for the URIs collected in HW1. The dataset contained **858 unique URI-Rs**, confirmed using the command:

```bash
wc -l uris_final.txt
```

Output:

```
858 uris_final.txt
```

This meant that the final dataset should produce **858 TimeMap files**.

### Installing and Running MemGator

MemGator was run locally on the CS server using the command-line version of the tool. Each URI-R was queried against multiple web archives using the required `archives.json` configuration file provided for the course.

The core command used for querying archives was:

```bash
./memgator -c "ODU CS432 dkone002@odu.edu" \
-a https://raw.githubusercontent.com/odu-cs432-websci/public/main/archives.json \
-F 2 -f JSON <URI-R>
```

To process all URIs automatically, I used a `while` loop to iterate through the list of URIs and generate TimeMaps for each one. Each URI was hashed using MD5 so that the resulting TimeMaps could be saved with unique filenames.

The script used for generating the TimeMaps was:

```bash
while read url; do
  hash=$(echo -n "$url" | md5sum | cut -d " " -f1)
  ./memgator -c "ODU CS432 dkone002@odu.edu" \
  -a https://raw.githubusercontent.com/odu-cs432-websci/public/main/archives.json \
  -F 2 -f JSON "$url" > timemaps/$hash.json
  sleep 15
done < uris_final.txt
```

The `sleep 15` command was included to prevent sending requests too quickly to the archives, which could lead to connection errors or blocking.

### Issues Encountered During TimeMap Collection

The TimeMap collection process took several hours and involved multiple troubleshooting steps.

Initially, the script appeared to run correctly, but the resulting TimeMap files contained no mementos. This was traced to a combination of issues, including:

* The process being interrupted when my computer entered sleep mode.
* Losing connection to the university server during execution.
* Some commands producing empty files due to interrupted archive requests.

To resolve these issues, I:

* Adjusted my computer's **power settings** to prevent the system from sleeping during the process.
* Deleted the incomplete TimeMaps that had been generated during the interrupted run.
* Re-ran the MemGator script from scratch so that all URIs could be queried successfully.

After allowing the script to run uninterrupted, the final count of generated TimeMaps matched the number of URIs in the dataset.

Verification was done using:

```bash
ls timemaps | wc -l
```

Output:

```
858
```

This confirmed that a TimeMap was generated for every URI in the dataset.

---

## Q2. Analyze Mementos Per URI-R

After generating the TimeMaps, I analyzed how many mementos each URI had by writing a Python script that parsed the JSON files and counted the number of archived snapshots.

The script iterated through each TimeMap and counted the number of entries in the `mementos.list` field.

The analysis script was executed using:

```bash
python3 count_mementos.py
```

Because the number of distinct memento counts was very large, the results were grouped into bins so the table could remain readable, as suggested in the assignment instructions.

### Distribution of Mementos per URI-R

|   Mementos | URI-Rs |
| ---------: | -----: |
|          0 |    493 |
|       1–10 |    111 |
|      11–50 |    115 |
|     51–100 |     46 |
|    101–500 |     47 |
|   501–1000 |     25 |
|  1001–5000 |      2 |
| 5001–10000 |      4 |
|     10001+ |     11 |

These results show that **a large portion of the dataset was not archived at all**. Out of 858 URIs, **493 had zero mementos**, meaning no archived versions were found across the archives queried by MemGator.

At the same time, some URIs had extremely large numbers of archived versions.

The highest counts observed included:

```
10254 | 4
12877 | 7
```

This means that **seven URI-Rs had more than 12,000 archived snapshots**, indicating that they are likely very popular or frequently crawled websites.

### Q: What URI-Rs had the most mementos? Did that surprise you?

The URI-Rs with the most mementos had **over 12,000 archived versions**, which suggests that they are highly popular or long-standing websites that are frequently archived by multiple web archives. These types of sites tend to receive many crawls over time, especially if they are major news sources, institutional websites, or widely referenced pages.

While it was somewhat surprising to see counts exceeding ten thousand archived snapshots, the overall distribution also reflects an important concept discussed in class: **a large portion of the web is never archived**. Nearly **57% of the URIs in this dataset had zero archived versions**, showing that many web pages remain completely absent from web archives.

This contrast highlights the uneven nature of web preservation, where well-known sites are archived extensively while many smaller or less visible pages are never captured.

---

## Summary

In this assignment, I successfully:

* Generated **858 TimeMaps** using MemGator.
* Queried multiple web archives for each URI-R.
* Parsed the resulting TimeMaps using Python.
* Analyzed the number of archived snapshots per URI.
* Identified patterns in how frequently different sites are archived.

The results show that while some websites are archived thousands of times, **most pages in the dataset had few or no archived versions**, reinforcing the idea that large portions of the web remain unpreserved.

---

## Files Included in Repository

The following files are included in the GitHub repository for this assignment:

* `HW3-report.md`
* `count_mementos.py`
* `timemaps/` directory containing all generated TimeMaps

## References

1. Brunelle, J. – CS432 Course Materials and Assignment Instructions.
2. MemGator Documentation – https://github.com/oduwsdl/memgator
3. MDN Web Docs – JSON format reference.
4. Python Software Foundation – Python 3 Documentation.
5. GNU Coreutils – Linux command line utilities (wc, ls, grep).
