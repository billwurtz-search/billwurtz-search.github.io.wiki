## `length:`

The `length:` argument allows you to filter questions or answers by their length. This can be combined with a search query like [other arguments](Home#arguments).

---

### Syntax:

$$[\enspace \text{length:} \enspace , \enspace \text{'<' OR '>'} \enspace , \enspace \langle \text{number} \rangle \enspace]$$

---

### Relationship with filters

* *Question & Answer*: Shows QnA if **either the question *OR* the answer** passes <abbr title="the &quot;filter:&quot; rule">rule</abbr>.
* *Questions Only*: Shows QnA if the **question** passes rule.
* *Answers Only*: Shows QnA if the **answer** passes rule.
* *Must be in Both*: Shows QnA if **both the question *AND* the answer** passes rule.
* *Exclusively Ques*: Shows QnA only if **the question passes rule, and the answer doesn't**.
* *Exclusively Answ*: Shows QnA only if **only the answer passes rule, and the question doesn't**.
* *Dates Only* **&** *Include Dates*: **None.**

---

### Examples:

* *[`hello length:>500`](https://billwurtz-search.github.io/?q=hello+length:%3E500)* searches<sup>[\[?\]](https://en.wiktionary.org/wiki/search#Noun)</sup> any QnA including the word *"hello"* that has [a field](#relationship-with-filters) which is longer than 500 characters in length.
* *[`length:<10`](https://billwurtz-search.github.io/?q=length:%3C10)* searches any QnA that has a field which is less than 10 characters in length.
* *[`hello length:>300 length:<500`](https://billwurtz-search.github.io/?q=hello+length:%3E300+length:%3C500)* searches any QnA including the word *"hello"* that has a field which is between 301 and 499 characters in length.


---