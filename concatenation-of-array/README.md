# Concatenation of Array

<!-- lc-pusher:problem:start -->
## Problem brief

![Difficulty: Easy](https://img.shields.io/badge/Difficulty-Easy-087f5b?style=flat-square) ![Approaches: 1](https://img.shields.io/badge/Approaches-1-6550c3?style=flat-square) ![Languages: 1](https://img.shields.io/badge/Languages-1-246895?style=flat-square)

[Open on LeetCode](https://leetcode.com/problems/concatenation-of-array/) · **1** approach · [Compare approaches](#approach-comparison) · [Read the walkthroughs](#walkthroughs)

Given an integer array nums of length n, return an array of length 2n where the original array is repeated twice. The output is a single concatenated array containing the elements of nums followed by nums again.

## Approach comparison

| Approach | Language | Time | Space |
| :--- | :--- | :--- | :--- |
| 1 · Concatenation of Array | Java | O(n) where n is the length of nums, because the algorithm iterates through the input array exactly once. | O(n) auxiliary space where n is the length of nums, because a new result array of size 2n must be allocated. |

## Walkthroughs

### Java · [View solution](solution.java)

#### Approach 1 · Concatenation of Array

> **Key idea:** Copy each element from the input array into two corresponding positions in a new result array of double the length in a single pass.

The implementation creates a new integer array res of size n \* 2. It then loops through each index i from 0 to n-1, assigning nums\[i\] to both res\[i\] and res\[i + n\]. Finally, it returns the populated res array.

<details>
<summary>Walk through the approach</summary>

**Dry run**

nums = \[1, 2, 1\], n = 3, res = \[0, 0, 0, 0, 0, 0\]. i = 0: res\[0\]=1, res\[3\]=1. i = 1: res\[1\]=2, res\[4\]=2. i = 2: res\[2\]=1, res\[5\]=1. Result: \[1, 2, 1, 1, 2, 1\].

**Execution flow**

```mermaid
flowchart TD
  start(["Start"])
  step0["Determine the length n of the input array nums."]
  step1["Initialize a new result array res of size 2 n."]
  step2["Loop through each index i from 0 to n - 1."]
  step3["Assign nums i to res i and res i + n ."]
  step4["Return the completed res array."]
  finish(["Done"])
  start --> step0 --> step1 --> step2 --> step3 --> step4 --> finish
  classDef bookend fill:#c4f7e7,stroke:#268c75,color:#16372f,stroke-width:2px
  classDef lavender fill:#e9e3ff,stroke:#8269cc,color:#312354,stroke-width:2px
  classDef sky fill:#dcf0ff,stroke:#4d87b5,color:#203952,stroke-width:2px
  class start,finish bookend
  class step0 lavender
  class step1 sky
  class step2 lavender
  class step3 sky
  class step4 lavender
```

**Trade-off**

Requires additional memory proportional to the output size since a new array is allocated instead of modifying the input in place.

</details>

<!-- lc-pusher-records:problem eyJ0aXRsZSI6IkNvbmNhdGVuYXRpb24gb2YgQXJyYXkiLCJkaWZmaWN1bHR5IjoiRWFzeSIsIm92ZXJ2aWV3IjoiR2l2ZW4gYW4gaW50ZWdlciBhcnJheSBudW1zIG9mIGxlbmd0aCBuLCByZXR1cm4gYW4gYXJyYXkgb2YgbGVuZ3RoIDJuIHdoZXJlIHRoZSBvcmlnaW5hbCBhcnJheSBpcyByZXBlYXRlZCB0d2ljZS4gVGhlIG91dHB1dCBpcyBhIHNpbmdsZSBjb25jYXRlbmF0ZWQgYXJyYXkgY29udGFpbmluZyB0aGUgZWxlbWVudHMgb2YgbnVtcyBmb2xsb3dlZCBieSBudW1zIGFnYWluLiIsIm5vdGVzIjp7ImI3MTZlZmY2ZDcxNDkyZGUwMGI0YzZjN2RlMTk3MWI3OTY3NmYyNGZlODM2MzZjMzhmYzFjZjM0OTQxYzY2YjgiOnsic2NoZW1hIjoyLCJuYW1lIjoiQ29uY2F0ZW5hdGlvbiBvZiBBcnJheSIsInByb2JsZW1PdmVydmlldyI6IkdpdmVuIGFuIGludGVnZXIgYXJyYXkgbnVtcyBvZiBsZW5ndGggbiwgcmV0dXJuIGFuIGFycmF5IG9mIGxlbmd0aCAybiB3aGVyZSB0aGUgb3JpZ2luYWwgYXJyYXkgaXMgcmVwZWF0ZWQgdHdpY2UuIFRoZSBvdXRwdXQgaXMgYSBzaW5nbGUgY29uY2F0ZW5hdGVkIGFycmF5IGNvbnRhaW5pbmcgdGhlIGVsZW1lbnRzIG9mIG51bXMgZm9sbG93ZWQgYnkgbnVtcyBhZ2Fpbi4iLCJpZGVhIjoiQ29weSBlYWNoIGVsZW1lbnQgZnJvbSB0aGUgaW5wdXQgYXJyYXkgaW50byB0d28gY29ycmVzcG9uZGluZyBwb3NpdGlvbnMgaW4gYSBuZXcgcmVzdWx0IGFycmF5IG9mIGRvdWJsZSB0aGUgbGVuZ3RoIGluIGEgc2luZ2xlIHBhc3MuIiwiZXhwbGFuYXRpb24iOiJUaGUgaW1wbGVtZW50YXRpb24gY3JlYXRlcyBhIG5ldyBpbnRlZ2VyIGFycmF5IHJlcyBvZiBzaXplIG4gKiAyLiBJdCB0aGVuIGxvb3BzIHRocm91Z2ggZWFjaCBpbmRleCBpIGZyb20gMCB0byBuLTEsIGFzc2lnbmluZyBudW1zW2ldIHRvIGJvdGggcmVzW2ldIGFuZCByZXNbaSArIG5dLiBGaW5hbGx5LCBpdCByZXR1cm5zIHRoZSBwb3B1bGF0ZWQgcmVzIGFycmF5LiIsInRyYWNlIjoibnVtcyA9IFsxLCAyLCAxXSwgbiA9IDMsIHJlcyA9IFswLCAwLCAwLCAwLCAwLCAwXS4gaSA9IDA6IHJlc1swXT0xLCByZXNbM109MS4gaSA9IDE6IHJlc1sxXT0yLCByZXNbNF09Mi4gaSA9IDI6IHJlc1syXT0xLCByZXNbNV09MS4gUmVzdWx0OiBbMSwgMiwgMSwgMSwgMiwgMV0uIiwidGltZSI6Ik8obikgd2hlcmUgbiBpcyB0aGUgbGVuZ3RoIG9mIG51bXMsIGJlY2F1c2UgdGhlIGFsZ29yaXRobSBpdGVyYXRlcyB0aHJvdWdoIHRoZSBpbnB1dCBhcnJheSBleGFjdGx5IG9uY2UuIiwic3BhY2UiOiJPKG4pIGF1eGlsaWFyeSBzcGFjZSB3aGVyZSBuIGlzIHRoZSBsZW5ndGggb2YgbnVtcywgYmVjYXVzZSBhIG5ldyByZXN1bHQgYXJyYXkgb2Ygc2l6ZSAybiBtdXN0IGJlIGFsbG9jYXRlZC4iLCJ0cmFkZW9mZiI6IlJlcXVpcmVzIGFkZGl0aW9uYWwgbWVtb3J5IHByb3BvcnRpb25hbCB0byB0aGUgb3V0cHV0IHNpemUgc2luY2UgYSBuZXcgYXJyYXkgaXMgYWxsb2NhdGVkIGluc3RlYWQgb2YgbW9kaWZ5aW5nIHRoZSBpbnB1dCBpbiBwbGFjZS4iLCJzdGVwcyI6WyJEZXRlcm1pbmUgdGhlIGxlbmd0aCBuIG9mIHRoZSBpbnB1dCBhcnJheSBudW1zLiIsIkluaXRpYWxpemUgYSBuZXcgcmVzdWx0IGFycmF5IHJlcyBvZiBzaXplIDIgKiBuLiIsIkxvb3AgdGhyb3VnaCBlYWNoIGluZGV4IGkgZnJvbSAwIHRvIG4gLSAxLiIsIkFzc2lnbiBudW1zW2ldIHRvIHJlc1tpXSBhbmQgcmVzW2kgKyBuXS4iLCJSZXR1cm4gdGhlIGNvbXBsZXRlZCByZXMgYXJyYXkuIl19fX0= -->
<!-- lc-pusher:problem:end -->
