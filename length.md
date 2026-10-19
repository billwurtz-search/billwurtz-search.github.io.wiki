## `length:`

The `length:` argument allows you to filter questions or answers by their length. This can be combined with a search query like [other arguments](Home#arguments).

---

### Syntax:

$$[\enspace \text{length:} \enspace , \enspace \text{'<' OR '>'} \enspace , \enspace \langle \text{number} \rangle \enspace , \enspace [\enspace \text{'q' OR 'a'} \enspace] \enspace ]$$

---

### Examples:

* *[`2 friends length:>500a`](https://billwurtz-search.github.io/?q=2+friends+length:%3E500a)* searches any QnA including the phrase *"2 friends"* that has an answer that is longer than 500 characters in length.
* *[`length:<10`](https://billwurtz-search.github.io/?q=length:%3C10)* searches any QnA that has [a field](#default-state-when-fieldless) that is less than 10 characters in length.
* *[`length:>300q length:<500q`](https://billwurtz-search.github.io/?q=length:%3E300q+length:%3C500q)* searches any QnA that has a question that is between 301 and 499 characters in length.


---

### Default state when fieldless
When <abbr title="the 'q' or the 'a' at the end">a field</abbr> is not provided (e.g. `filter:>500`), it will default to either of these options depending on the *Search in* filter:

* *Question & Answer*: Shows QnA if **either the question *OR* the answer** passes the filter rule.
* *Questions Only*: Shows QnA if the **question** passes rule.
* *Answers Only*: Shows QnA if the **answer** passes rule.
* *Must be in Both*: Shows QnA if **both the question *AND* the answer** passes rule.
* *Exclusively Ques*: Shows QnA only if **the question passes rule, and the answer doesn't**.
* *Exclusively Answ*: Shows QnA only if **only the answer passes rule, and the question doesn't**.
* *Dates Only* **&** *Include Dates*: **None.**

---