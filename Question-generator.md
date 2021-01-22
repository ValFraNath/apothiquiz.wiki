# Random question generation system

The `question` API [endpoint](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-Documentation#get-get-a-random-question) allows you to generate a random question of a given type.

The format of the questions is always the same (`type`, `subject`, `answers` & `goodAnswer`), it's the type that allows the question to be interpreted correctly.


### Types of questions

| Type | Wording                                    | Subject        | Answers        |
| ---- | ------------------------------------------ | -------------- | -------------- |
| 1    | Which molecule belongs to this class ?     | A class        | 4 molecules    |
| 2    | What class does this molecule belong to ?  | A molecule     | 4 classes      |
| 3    | Which molecule belongs to this system ?    | A system       | 4 molecules    |
| 4    | What system does this molecule belong to ? | A molecule     | 4 systems      |
| 5    | What indication has this molecule ?        | A molecule     | 4 indications  |
| 6    | What side effect has this molecule ?       | A molecule     | 4 side effects |
| 7    | What interactions has this molecule ?      | A molecule     | 4 interactions |
| 8    | Which molecule has this indication ?       | An indication  | 4 molecules    |
| 9    | Which molecule has this side effect ?      | A side effect  | 4 molecules    |
| 10   | Which molecule has this interaction ?      | An interaction | 4 molecules    |