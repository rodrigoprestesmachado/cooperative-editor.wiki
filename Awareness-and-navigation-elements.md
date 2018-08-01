# Version 0.2.0 (latest)

| Event | Component | Type | Awareness |
| --- | :---: | :---: | --- |
| When the user connects | Participants | Push | Abstract sound comparable with a bip (Earcon) + text-to-speech number of participants + text-to-speech word "participants" + Text-to-speech name of each connected user |
| When another user connects or disconnects | | Push | text-to-speech of the user name who enters or leaves + text-to-speech of the word connect/disconnect  |
| Alt + shift + 1 | | Pull | Describe the participants status through text-to-speech  |
| Crtl + 1 | | Navigation | Move the cursor to the chat  |
| Send Message | Chat | Push | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect + text-to-speach name of message owner |
| Receive Message | | Push | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect |
| When another user is typing | | Push | Concrete sound of keyboard typing (Auditory Icon) |
| Alt + number (from 1 to 9) | | Pull | Read the last messages according to the number entered through text-to-speech |
| Crtl + 2  | | Navigation | Move the cursor (focus) to the Sound Chat input message component |
| When someone agree  | Rubric | Push |  |
| Alt + shift + 2  | | Pull | Describe the rubric status through text-to-speech  |
| Start editing | Editor | Pull |  Abstract sound (Earcon) transformed by one effect  |
| End editing |  | Pull | Abstract sound (Earcon) transformed by one effect  |
| Alt + shift + 3 |  | Pull | Read the produced text |
| Crtl + 3 |  | Navigation | Move the cursor to the editor area + abstract sound (Earcon)   |

# Version 0.1.0

### Awareness by push

| System Event | Awareness element |
| --- | --- |
| When the user connects | Abstract sound comparable with a bip (Earcon) + text-to-speech number of participants + text-to-speech word "participants" + Text-to-speech name of each connected user |
| When another user connects or disconnects | text-to-speech of the user name who enters or leaves + text-to-speech of the word connect/disconnect  |
| Send Message | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect + text-to-speach name of message owner |
| Receive Message | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect |
| Typing | Concrete sound of keyboard typing (Auditory Icon) transformed by one effect |
| Start editing | Abstract sound (Earcon) transformed by one effect  |
| End editing | Abstract sound (Earcon) transformed by one effect  |

### Sound awareness by pull
| Shortcut | Awareness element |
| --- | --- |
| shift + arrow up | Describe the participants status through text-to-speech  |
| shift + arrow down  | Describe the rubric status through text-to-speech  |
| shift + arrow right   | Read the last five messages of the Sound Chat through text-to-speech  |
| shift + arrow left   | Move the cursor (focus) to the Sound Chat input message component |

### Available sound effects (0.1.0 and 0.2.0)
* Clean (no effect)
* Delay
* Reverb
* Wahwah