# Random question generation system

The `question` API [endpoint](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-Documentation#get-get-a-random-question) allows you to generate a random question of a given type.

The format of the questions is always the same (`subject`,`goodAnswer` & `badAnswers`), it's the type that allows the question to be interpreted correctly.

### Type 1 
The wording of the question gives you a class, and 4 molecules, you have to find which molecule belongs to the given class.
- `subject` is the given class
- `goodAnswer` is the molecule belonging to the class
- `badAnwsers` are the molecules not belonging to the class

