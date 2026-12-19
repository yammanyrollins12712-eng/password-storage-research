# Password storage and sign-in performance

**Python · Authentication · Performance testing · December 2026**

If two people choose the same password, will their stored values match? How long does it take to check a password at sign-in? I ran two separate experiments on an Apple M3 Pro MacBook using synthetic data.

**The clearest result came from the same 30 accounts.** Of the 75 pairs that shared a password, all 75 had matching stored values with unsalted SHA-256. After I gave each account a unique salt, none of those pairs matched. The accounts still shared passwords.

![Mean and 95th percentile verification times for four password hashing methods, followed by a comparison of 75 account pairs before and after salting.](password-study.gif)

[View the study on my portfolio](https://yammany-rollins.vercel.app/#password-storage)

## How I counted matching pairs

I created five groups of six accounts. Everyone in a group shared one synthetic password. Each group gave me 15 distinct pairs to compare, for 75 pairs overall. I counted a match only when both accounts had the same stored value.

## How I measured verification time

For the timing experiment, I used 30 distinct synthetic passwords. I warmed up each implementation, randomized the trial order, and ran three trials per password for each of six methods. That gave me **540 trials**. All 18 separate functional tests accepted the correct password and rejected a modified one.

The table shows how long the password check took locally. A full sign-in would also include steps such as fetching the account record and making a network request.

| Method | Mean (ms) | 95th percentile (ms) |
| --- | ---: | ---: |
| PBKDF2 | 140.048 | 146.718 |
| bcrypt | 183.942 | 189.194 |
| scrypt | 36.714 | 38.978 |
| Argon2id | 14.694 | 15.756 |
| SHA-256 | 0.000411 | 0.000434 |
| Salted SHA-256 | 0.000445 | 0.000478 |

The 95th percentile (P95) shows the time at or below which roughly 95% of trial results fell. I timed the four password hashing methods individually. For the two SHA-256 baselines, I averaged batches of 1,000 checks to reduce timer noise. Their P95 values describe batch averages.

## What I would test next

The four password hashing methods used different settings, so the timing results alone cannot rank their security. In a follow-up, I would give each method the same target verification time on the same machine, then measure CPU and memory use during concurrent sign-ins.

This repository summarizes my individual research at Montclair State University. It contains only this overview and the animated chart.

[Yammany Rollins](https://github.com/yammanyrollins12712-eng)
