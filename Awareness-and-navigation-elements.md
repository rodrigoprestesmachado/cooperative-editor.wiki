# Version 0.2.0 (latest)

| Event | Component | Type | Awareness |
| --- | :---: | :---: | --- |
| When the user connects | Participants | push | Abstract sound comparable with a bip (Earcon) + text-to-speech number of participants + text-to-speech word "participants" + Text-to-speech name of each connected user |
| When another user connects or disconnects | | push | text-to-speech of the user name who enters or leaves + text-to-speech of the word connect/disconnect  |
| Alt + shift + 1 | | pull | Describe the participants status through text-to-speech  |
| Crtl + 1 | | navigation | Move the cursor to the chat  |
| Send Message | Chat | push | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect + text-to-speach name of message owner |
| Receive Message | | push | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect |
| Typing | | push | Concrete sound of keyboard typing (Auditory Icon) transformed by one effect |
| Alt + number (from 1 to 9) | | pull | Read the last messages according to the number entered through text-to-speech  |
| Crtl + 2  | | navigation | Move the cursor (focus) to the Sound Chat input message component |
| Alt + shift + 2  | Rubric | pull | Describe the rubric status through text-to-speech  |
| Start editing | Editor | pull |  Abstract sound (Earcon) transformed by one effect  |
| End editing |  | pull | Abstract sound (Earcon) transformed by one effect  |
| Alt + shift + 3 |  | pull | Read the produced text |
| Crtl + 3 |  | navigation | Move the cursor to the editor area  |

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