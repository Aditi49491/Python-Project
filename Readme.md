# People You May Know: A Social Network Recommendation System

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A "People You May Know" recommendation system, similar to those found on social media platforms like Facebook and LinkedIn. This project is built entirely in **pure Python**, without any external libraries, to suggest potential friends to a user based on the number of mutual connections they share.

The focus of this project is to implement an efficient recommendation algorithm using core Python data structures and logic.

---

## 🚀 Features

-   **Mutual Connection-Based Recommendations:** Suggests potential friends by identifying "friends of friends."
-   **Ranked Suggestions:** Recommendations are sorted based on the number of mutual connections, from most to least.
-   **Pure Python Implementation:** Built with zero external dependencies, relying only on standard Python data structures like dictionaries, sets, and lists.
-   **Efficient:** Utilizes the strengths of hash-based data structures (sets and dictionaries) for fast lookups and intersection operations.

---

## ⚙️ How It Works

The recommendation algorithm follows a simple yet effective logic: "If two people share many common friends, they are likely to know each other."

The process for recommending friends to a `target_user` is as follows:

1.  **Identify Friends of Friends:** The algorithm first generates a set of all friends of the `target_user`'s immediate friends.
2.  **Filter Candidates:** From this set, it removes anyone who is already a friend of the `target_user` and the `target_user` themself. The remaining individuals are the recommendation candidates.
3.  **Calculate Mutual Friends:** For each candidate, the system calculates the number of mutual friends they share with the `target_user`. This is done efficiently by finding the **intersection** of the `target_user`'s friend set and the candidate's friend set.
4.  **Rank and Sort:** The candidates are then ranked in descending order based on their mutual friend count.
5.  **Return Suggestions:** The final, sorted list of candidates is returned as the recommendation.

---

## 🛠️ Requirements

-   Python 3.8 or higher.
-   No external packages are needed.

---

## 📦 Setup and Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/people-you-may-know.git](https://github.com/your-username/people-you-may-know.git)
    cd people-you-may-know
    ```

2.  **Run the main script:**

    Execute the `main.py` script from your terminal, providing a user ID for whom you want to generate recommendations.

    ```bash
    python main.py --user_id <ID>
    ```
    For example, to get recommendations for User `0`:
    ```bash
    python main.py --user_id 0
    ```

---

## ✨ Example

Consider the following social network graph where connections represent friendships:

```
User 0: [1, 2]
User 1: [0, 3, 4]
User 2: [0, 3]
User 3: [1, 2, 4]
User 4: [1, 3]
```

If we ask for recommendations for **User 0**:

-   The script will identify friends of User 0's friends (User 1 and User 2). This gives us candidates `{3, 4}`.
-   It will then calculate mutual friends for each candidate:
    -   **Candidate 3:** Mutual friends with User 0 are `{1, 2}`. (Count: 2)
    -   **Candidate 4:** Mutual friends with User 0 is `{1}`. (Count: 1)
-   The candidates are ranked by the count.

**Expected Output:**

```
Recommendations for User 0:
[3, 4]
```

---

## 📁 Project Structure

```
.
├── main.py             # Main script to run the recommendation logic
├── social_network.py   # Contains the core algorithm and data representation
└── README.md           # This file
```

