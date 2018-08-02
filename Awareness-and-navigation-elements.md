# Version 0.2.0 (latest)

| Component | System Event | Type | Action |
| :---: | --- | :---: | --- |
| Participants | When the user connects | Push | Plays an abstract sound (Earcon) of a sequence of notes that reminds a bell <br/>+<br/> Speaks through text-to-speech (TTS) number of participants + Speaks the word _participants_ (**note:** all messages are localized in Portuguese, Spanish and English) <br/>+<br/> TTS name of each connected user |
| | When other user connects or disconnects | Push | Speaks the name of the user who enters or leaves <br/>+<br/> Speaks the words _entered_ or _left_ |
|| alt + shift + 1 | Pull | Describes through TTS the number of the rounds of each participant  |
|| crtl + 1 | Navigation | Moves the cursor to the top of the list of connected participants <br/>+<br/> Plays an Earcon that reminds a vibration   |
|Chat| When the user sends a message | Push | Plays an Earcon that remembers a soap ball bursting <br/>+<br/> Speaks the name of message owner|
|| When the user receives a message | Push | Plays an Earcon that remembers a soap ball bursting |
|| When other user is typing | Push | Concrete sound (Auditory Icon) of a user typing in a computer keyboard |
|| alt + number <br/> (from 1 to 9) | Pull | Speaks the latest messages according to the number entered through TTS |
|| crtl + 2 | Navigation | Moves the cursor to the chat input field <br/>+<br/> Plays an Earcon that reminds a vibration |
| Rubric | When someone agreed that a goal was achieved | Push | Plays an Earcon notification <br/>+<br/> The name of the users that agreed with that the goal was achieved |
|| alt + shift + 2  | Pull | Describes who agreed that a goal was achieved through TTS |
|Editor| When a user starts to edit a text | Push | Plays an Earcon notification <br/>+<br/> Speaks the name of the user who started to edit the text |
|| When a user stops to edit a text | Push | Plays an Earcon notification <br/>+<br/>  Speaks the name of the users who stoped to edit the text |
|| When the user enables the history of contributions | Push | Plays an Earcon that remembers the beating of two pool balls |
|| When the user advances in the history of contributions | Push | Plays an Earcon that remembers the beating of two pool balls |
|| When the user goes back in the history of contributions | Push | Plays an Earcon that remembers the beating of two pool balls |
|| alt + shift + 3 |  Pull | Speaks the produced text |
|| crtl + 3 | Navigation | Moves the cursor to the editor area <br/>+<br/> Plays an Earcon that reminds a vibration |



# Version 0.1.0

### Awareness by push

| System Event | Awareness element |
| --- | --- |
| When the user connects | Abstract sound comparable with a bip (Earcon) + text-to-speech number of participants + text-to-speech word "participants" + Text-to-speech name of each connected user |
| When another user connects or disconnects | text-to-speech of the user name who enters or leaves + text-to-speech of the word connect/disconnect  |
| Send Message |  Abstract sound similar a soap ball bursting (Earcon) transformed by one effect + text-to-speach name of message owner |
| Receive Message | Abstract sound similar a soap ball bursting (Earcon) transformed by one effect |
| Typing | Concrete sound of keyboard typing (Auditory Icon) transformed by one effect |
| Start editing | Abstract sound (Earcon) transformed by one effect  |
| End editing | Abstract sound (Earcon) transformed by one effect  |

### Sound awareness by pull
| Shortcut | Awareness element |
| --- | --- |
| shift + arrow up | Describes the participants status through text-to-speech  |
| shift + arrow down  | Describes the rubric status through text-to-speech  |
| shift + arrow right   | Reads the last five messages of the Sound Chat through text-to-speech  |
| shift + arrow left   | Moves the cursor (focus) to the Sound Chat input message component |

### Available sound effects (0.1.0 and 0.2.0)
* Clean (no effect)
* Delay
* Reverb
* Wahwah