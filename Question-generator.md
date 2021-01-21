# Random question generation system

The `question` API [endpoint](https://github.com/nathanaelhoun/glowing-octo-guacamole/wiki/API-Documentation#get-get-a-random-question) allows you to generate a random question of a given type.

The format of the questions is always the same (`type`, `subject`, `answers` & `goodAnswer`), it's the type that allows the question to be interpreted correctly.

---

### Type A  : **_Which molecule belongs to this class_** ?

The wording of the question gives you a class, and 4 molecules, you have to find which molecule belongs to the given class.

### Type B : ***_What class does this molecule belong to_*** ? 

The wording of the question gives you a molecule, and 4 classes, you have to find to which class the molecule belongs.

### Type C  : **_Which molecule belongs to this system** ?

The wording of the question gives you a system, and 4 molecules, you have to find which molecule belongs to the given system.

### Type D : ***_What system does this molecule belong to_*** ? 

The wording of the question gives you a molecule, and 4 systems, you have to find to which system the molecule belongs.


