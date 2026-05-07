# Annex Technologies Assessment Submission

## Candidate Information

| Field        | Details                        |
|--------------|-------------------------------|
| **Name**     | [Maryann Mweru Wambui]               |
| **Date**     | May 2026                       |
| **Role**     | Software Developer             |
| **Duration** | 2 Hours                        |

---

## Submission Structure

```
Annex_Assessment_<YourName>/
├── pth_factor.c        # Question 1 — C
├── top_students.sql    # Question 2 — MySQL
├── top_articles.cpp    # Question 3 — C++
└── README.md           # This file
```

---

## Question 1: Find the p-th Factor (`pth_factor.c`)

### Approach
Given two integers `n` and `p`, the solution finds the **p-th smallest factor** of `n`.

Instead of iterating all the way to `n` (which would be too slow for `n ≤ 10¹⁵`), the algorithm iterates only up to **√n**, collecting factor pairs into two separate arrays:
- `small[]` — factors less than or equal to √n (already in ascending order)
- `large[]` — their complements `n/i` (reversed to be ascending)

These are merged logically and the p-th element (1-based) is returned. If fewer than `p` factors exist, `0` is returned.

### Time Complexity
`O(√n)` — efficient for `n` up to `10¹⁵`

### How to Compile & Run
```bash
gcc pth_factor.c -o pth_factor -lm
echo "10 3" | ./pth_factor
# Expected output: 5
```

### Test Cases

| n   | p  | Expected Output | Explanation                        |
|-----|----|-----------------|------------------------------------|
| 10  | 3  | 5               | Factors: {1, 2, 5, 10} → 3rd = 5  |
| 1   | 1  | 1               | Only factor of 1 is 1              |
| 10  | 10 | 0               | Only 4 factors exist               |

---

## Question 2: Top Scoring Students (`top_students.sql`)

### Approach
Retrieves the **3 highest-scoring students** using:
- `ORDER BY SCORE DESC` — highest scores first
- `ID ASC` as a tiebreaker for equal scores (e.g. Dick ID=4 ranks above Jerry ID=10, both at 85.0)
- `LIMIT 3` — only top 3 results

### Query
```sql
SELECT ID, NAME
FROM STUDENT
ORDER BY SCORE DESC, ID ASC
LIMIT 3;
```

### Expected Output

| ID | NAME |
|----|------|
| 6  | Sid  |
| 7  | Tom  |
| 4  | Dick |

---

## Question 3: Top Articles API (`top_articles.cpp`)

### Approach
Fetches and ranks articles from the HackerRank Articles API across all paginated pages.

**Steps:**
1. Fetch page 1 to retrieve `total_pages`
2. Loop through all pages using `libcurl`, collecting article data
3. Determine article name: use `title` if not null, else `story_title`, else skip
4. Treat `null` `num_comments` as `0`
5. Sort by `num_comments` descending, then alphabetically descending by name as tiebreaker
6. Return the top `limit` article names

### Dependencies
- `libcurl` — HTTP requests
- `nlohmann/json` (single-header `json.hpp`) — JSON parsing

### How to Compile & Run
```bash
# Install libcurl
sudo apt install -y libcurl4-openssl-dev

# Download JSON header
wget https://github.com/nlohmann/json/releases/download/v3.11.3/json.hpp

# Compile
g++ top_articles.cpp -o top_articles -lcurl -std=c++17

# Run
echo "2" | ./top_articles
```

### Expected Output (limit = 2)
```
UK votes to leave EU
F.C.C. Repeals Net Neutrality Rules
```

---

## Environment

| Tool       | Version / Details         |
|------------|---------------------------|
| OS         | Ubuntu (Linux)            |
| C Compiler | GCC with `-lm`            |
| C++        | GCC with `-std=c++17`     |
| SQL Client | DBeaver                   |
| Editor     | Visual Studio Code        |
| Libraries  | libcurl, nlohmann/json    |

---

*Submitted to Annex Technologies Limited — Talent Acquisition Team*
