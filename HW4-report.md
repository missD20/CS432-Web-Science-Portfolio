# HW4-report

## Q1. Analyze Datetimes of Mementos

### Process

To analyze the relationship between the age of each URI-R and its number of mementos, I used the TimeMap JSON files generated in HW3. Each file contains a list of mementos with associated datetimes.

I wrote a Python script (`analyze_mementos.py`) that:

1. Iterates through all TimeMap files in the `timemaps/` directory.
2. Extracts the datetime of the earliest memento for each URI-R.
3. Computes the age in days relative to the collection date (March 25, 2026).
4. Counts the total number of mementos per URI-R.
5. Stores both values for visualization.
6. Identifies the URI-R(s) with the oldest memento and the highest number of mementos.

The script also identifies:

* The URI-R with the oldest memento.
* The number of URI-Rs with age less than one week.

---

### Results Summary

| Metric                   | Value |
| ------------------------ | ----- |
| Total URI-Rs analyzed    | 858   |
| Oldest age (days)        | 10685 |
| URI-Rs with age < 1 week | 0     |
| Maximum mementos         | 12877     |
| Top URI-R files with max mementos | bfcbd7c748d59fdbc5577435671dc5b1.json, 38952df4d70612c355bff3459b8c375d.json, a65e34d4c7362f678a751fd482123f6c.json, be219d1009075b1a6b0b2d5e5ebca503.json, 46246eb904f78cfdea370053c1a389ba.json, fbb5e23ba0dcab97a6a2230dd9c49364.json, 81fb90c387b8a021235f6a4396be1fd7.json     |

---

### Scatterplot

A scatterplot was generated using `matplotlib`, where:

* **X-axis** represents age in days.
* **Y-axis** represents the number of mementos.

![Scatterplot of Age vs Number of Mementos](scatterplot.png)

---

**Q: What can you say about the relationship between the age of a URI-R and the number of its mementos?**
There is a general positive relationship between the age of a URI-R and the number of its mementos. Older URI-Rs tend to have more mementos because they have existed longer and therefore have had more opportunities to be archived over time. However, the relationship is not strictly linear. Some URI-Rs with high age have relatively few mementos, while others have extremely high counts. This suggests that factors such as popularity, frequency of updates, and archival policies also influence how often a page is captured.

**Q: What URI-R had the oldest memento? Did that surprise you?**
The URI-R corresponding to the file:

`bfcbd7c748d59fdbc5577435671dc5b1.json`

had the oldest memento, with an age of 10685 days. This was somewhat surprising because it indicates that at least one resource in the dataset has been archived for several decades. It highlights the long-term preservation capabilities of web archives and suggests that some URI-Rs are highly persistent over time.

**Q: How many URI-Rs had an age of < 1 week?**
0 URI-Rs had an age of less than one week. This indicates that none of the collected URI-Rs were newly archived during the same week as data collection. This suggests that the dataset primarily consists of established web resources rather than newly created or recently archived pages.

---

### Code Used

```python
import json
import os
from datetime import datetime
import matplotlib.pyplot as plt

# Collection date for computing ages
collection_date = datetime(2026, 3, 25)

ages = []
memento_counts = []
uri_files = []

oldest_age = 0
oldest_uri_file = ""

less_than_week = 0

# Track the maximum mementos
max_mementos = 0
top_uri_files = []

for file in os.listdir("../HW3/timemaps"):
    path = os.path.join("../HW3/timemaps", file)
    try:
        with open(path) as f:
            data = json.load(f)
        if "mementos" in data and "list" in data["mementos"]:
            mementos = data["mementos"]["list"]
            if len(mementos) > 0:
                first_datetime = mementos[0]["datetime"]
                first_datetime = datetime.strptime(first_datetime, "%Y-%m-%dT%H:%M:%>
                age_days = (collection_date - first_datetime).days
                count = len(mementos)

                ages.append(age_days)
                memento_counts.append(count)
                uri_files.append(file)

                # Track oldest memento
                if age_days > oldest_age:
                    oldest_age = age_days
                    oldest_uri_file = file

                # Track URI-Rs < 1 week old
                if age_days < 7:
                    less_than_week += 1

                # Track top URI-Rs by mementos
                if count > max_mementos:
                    max_mementos = count
                    top_uri_files = [file]  # start new list
                elif count == max_mementos:
                    top_uri_files.append(file)  # add to list

    except:
        continue

# Print summary
print("Oldest age (days):", oldest_age)
print("File with oldest memento:", oldest_uri_file)
print("URI-Rs with age < 1 week:", less_than_week)
print("Maximum mementos:", max_mementos)
print("Top URI-R files with max mementos:", top_uri_files)

# Scatterplot
plt.scatter(ages, memento_counts, alpha=0.7)

# Optionally highlight top URI-R(s)
for i, file in enumerate(uri_files):
    if file in top_uri_files:
        plt.scatter(ages[i], memento_counts[i], color='red', edgecolor='black', s=10>

plt.xlabel("Age (days)")
plt.ylabel("Number of Mementos")
plt.title("Age vs Number of Mementos")
plt.savefig("scatterplot.png")
```

---

## Q2. Explore ArchiveWeb.page and ReplayWeb.page

### Process

1. Installed the free ArchiveWeb.page browser extension (Webrecorder).
2. Archived 10 webpages related to a common topic of interest.
3. Exported the collection as a WARC file.
4. Loaded the WARC file into ReplayWeb.page for replay and inspection.

---

### WARC Details

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/c7ff615e-8ae8-4f25-8865-7da35d329136" />
<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/8bdbcb0f-fa4f-442d-8c0a-54b642e3c0a6" />


* **Google Drive link**: [Archived Collection](https://drive.google.com/file/d/1V5AHg8plkmLBgHoCYOb-2WlHnhRXnVqX/view?usp=sharing)
* **Total URLs**: 100
* **Pages**: 10
* **HTML URLs**: 55
* **Other file types (images, JSON, CSS, etc.)**: 100 each

*Some file types appear to have the same total because the count reflects URLs associated with each page, including repeated resources.*

**Q: Why did you choose this particular topic?**
I selected this topic because it aligns with my interests and allows exploration of how content across multiple webpages is preserved in web archives.

**Q: Did you have any issues in archiving the webpages?**
No major issues occurred. The pages were successfully archived locally in my browser and exported as a WARC file.

**Q: Do the archived webpages look like the original webpages?**
Yes, the archived webpages appear visually identical to the originals, including images, layout, and formatting.

**Q: How many URLs were archived in the WARC file? How does this compare to the number of Pages?**
The WARC file contains 100 URLs across 10 pages. This is consistent with expectations, although each page may reference multiple resources like images, CSS, or JSON files, which explains why total URLs exceed the number of pages.

---

### Bar Chart

A bar chart was generated using Python to visualize the number of URLs per file type.

![Bar chart of URLs by file type](warc_bar_chart.png)

The bar chart shows that **HTML URLs were 55**, while other file types (images, JSON, CSS, etc.) were counted as 100 each. This illustrates the composition of archived resources in the WARC file.

---

### Code Used

```python
import matplotlib.pyplot as plt

file_types = ["HTML", "Images", "JSON", "CSS"]
url_counts = [55, 100, 100, 100]

plt.bar(file_types, url_counts, color='skyblue')
plt.xlabel("File Type")
plt.ylabel("Number of URLs")
plt.title("Number of URLs in WARC by File Type")
plt.savefig("warc_bar_chart.png")
```

---

### References

* [ArchiveWeb.page](https://webrecorder.net/archivewebpage/)
* [ReplayWeb.page](https://replayweb.page/)
* [Matplotlib Documentation](https://matplotlib.org/)
* [MemGator](https://github.com/oduwsdl/MemGator)
* [Matplotlib Documentation](https://matplotlib.org/)
* [Python JSON Library](https://docs.python.org/3/library/json.html)
* [Memento Framework](https://mementoweb.org/)
* [Memento Quick Introduction](https://mementoweb.org/guide/)
* [archives.json resource](https://github.com/oduwsdl/archives.json)
