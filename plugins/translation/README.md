# Translation

Translate text, proofread non-native writing, and prepare replies in another
language while preserving conversation context.

## Skills

| Skill                                                                | Purpose                                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [`translate`](skills/translate/SKILL.md)                             | Select a specialist and carry context between translation tasks.                     |
| [`translate-to-native`](skills/translate-to-native/SKILL.md)         | Translate incoming text into the user's native language.                             |
| [`translate-to-non-native`](skills/translate-to-non-native/SKILL.md) | Translate the user's text into another language.                                     |
| [`proofread-non-native`](skills/proofread-non-native/SKILL.md)       | Correct non-native text and explain revisions in the user's native language.         |
| [`reply-in-non-native`](skills/reply-in-non-native/SKILL.md)         | Translate incoming messages and prepare replies in the other participant's language. |

The router requires the four specialist skills; each specialist can also be used
independently. The skills use the user's stated or established native language
and ask when necessary. Reply assistance does not send messages.

## Usage

Install this plugin using the
[repository installation instructions](../../README.md#installation), then ask,
for example:

> Use the translate skill to translate this text into Japanese.
