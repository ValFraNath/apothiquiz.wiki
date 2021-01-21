# Random question generation system

The `question` API [endpoint](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-Documentation#get-get-a-random-question) allows you to generate a random question of a given type.

The format of the questions is always the same (`type`, `subject`, `answers` & `goodAnswer`), it's the type that allows the question to be interpreted correctly.


### Types of questions

| Type | Wording                                    | Subject    | Answers     |
| ---- | ------------------------------------------ | ---------- | ----------- |
| 1    | Which molecule belongs to this class ?     | A class    | 4 molecules |
| 2    | What class does this molecule belong to ?  | A molecule | 4 classes   |
| 3    | Which molecule belongs to this system ?    | A system   | 4 molecules |
| 4    | What system does this molecule belong to ? | A molecule | 4 systems   |