dmx is intended to be:
 - an application for conducting interactive experiments
 - showing a collection of sequences that can contain text, images, sound, and video
 - which measures the response time for and possibly additional metrics from each sequence

# Denotation

## Card Stacks

### Information

Information at the beginning of a card stack can provide metadata about the sequence such as names, documentation, and default behaviors for the cards.

### Cards

Cards are the stimuli-providers in the testing sequences. They might contain text, images, sound, video, or a combination of these. Ultimately they are web documents rendered by the browser window allowing all functionality the browser supports, such as complex HTML, interactive JavaScript, animated CSS, etc… However, because most of the needed functionality is much simpler than a full web document, a suite of helpers provide the most common card types which can be extended to make configuring the experiment simple.

### Behaviors

Cards can be wrapped by behaviors to add control logic to the sequence. Behaviors could add constraints on progressing to the next card in the sequence, such as only moving forward after receiving an appropriate input from another card or card stack. They could indicate that a card ought to be skipped based on some input or event.

### Responses

Responses follow a sequence of cards and terminate the card stack. They indicate what kind of response is necessary and specify additional metrics to record if any are needed. A responses might require a yes or a no, for example, or merely any input to indicate understanding. It could record the coordinates on a screen where a click or a touch occurred, the key that was pressed, or the number of attempts made before entering the correct input.

## Output

The output consists of a series of event data from the application run.