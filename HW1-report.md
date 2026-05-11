HW1 - WEB SCIENCE INTRO
DIDI KONE-SOW
CS 432, Spring 2026
2/14/2026
--------------------------
Q1
--------------------------
<img width="691" height="464" alt="image" src="https://github.com/user-attachments/assets/2ccf979c-e04e-4ec4-9868-6e8f1d1d133f" />

The directed graph was constructed using the given link list. Each arrow represents a hyperlink from one webpage to another.
The structure was drawn using a graph visualization tool and included as an image in this report.

**Strongly Connected Component (SCC)**

SCC nodes are nodes where each node can reach every other node in the group.

SCC:
-A
-B
-C
-D
-G

Explanation:

A → B → A forms a cycle

B → C → D → A closes the loop

C → G → C also forms a cycle
Thus, all five nodes are mutually reachable.

**IN COMPONENT**

IN nodes can reach the SCC, but the SCC cannot reach them.

IN:
M

Explanation:
M → A, but no SCC node links back to M.

**OUT COMPONENT**

OUT nodes are reachable from SCC, but cannot reach SCC.

OUT:
H, L

Explanation:
D → H → L, but there is no path back to SCC.

**TENDRILS**

Tendrils connect to IN or OUT but not SCC.

Tendrils:
- E (from IN)
- F (from IN)
- O (from IN)
- J (toward OUT)
- N (toward OUT)

Explanation:

E → F → G, but cannot be reached from SCC, so E and F are tendrils from IN-side

O → J → N → L connects to OUT-side tendrils

These tendrils either originate from IN-side or reach OUT-side.

**TUBES**

Tubes connect IN to OUT without passing through SCC.

Tubes:
None

Explanation:
There is no direct path from M (IN) to H or L (OUT) without passing through SCC, so no tubes exist.

**DISCONNECTED NODES**

Disconnected:
K, I

Explanation:
K → I has no connection to SCC, IN, or OUT components.

-------------------------------------------------------------------------------------------------------
Q2
-------------------------------------------------------------------------------------------------------
**Step a:**

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/6f2c4d6e-8096-4624-9f44-782b180845b9" />

I loaded the webpage in a browser. The page displayed the User-Agent string sent by my browser, which identifies the browser
and operating system.

**Step b:**

```bash
curl -A "CS432/532" -i -L https://www.cs.odu.edu/~mweigle/courses/cs532/ua_echo.php
```

<img width="1115" height="628" alt="image" src="https://github.com/user-attachments/assets/0ce7d7eb-cbd5-4d19-b3db-125104358644" />

I used curl with options to follow redirects, display HTTP headers, and change the User-Agent field. The server returned HTTP
response headers and confirmed that the User-Agent was set to CS432/532.

**Step c:**

```bash
curl -A "CS432/532" -L https://www.cs.odu.edu/~mweigle/courses/cs532/ua_echo.php -o output.html
```

<img width="1115" height="628" alt="image" src="https://github.com/user-attachments/assets/b937a2e9-08b4-4744-9d5e-cfb7d1c141d8" />

I used curl to save the HTML output to a file using the -o option. The file output.html was created locally.

**Step d:**

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/46f23dc2-9289-4664-9991-01f79f06f446" />

I opened output.html in a browser. The page displayed the custom User-Agent, confirming that curl successfully saved the
webpage content.

--------------------------------------------------------------------------------------------------------------------------------------
Q3
--------------------------------------------------------------------------------------------------------------------------------------
I used a crawler that extracted links from each seed webpage and checked each link using HTTP headers. If the Content-Type was
text/html and the Content-Length was greater than 1000 bytes, the final redirected URI was printed and saved. I used multiple seed
pages until 500+ unique URIs were collected.

<img width="1115" height="628" alt="image" src="https://github.com/user-attachments/assets/06a673be-52ed-42d8-9931-76f7079d6a00" />
<img width="1115" height="628" alt="image" src="https://github.com/user-attachments/assets/1506dc4c-a18c-488e-b2ea-8d46a3c5e074" />

Seed pages used:
- https://weiglemc.github.io/
- https://www.odu.edu/
- https://cs.unc.edu/
- https://www.clemson.edu/
