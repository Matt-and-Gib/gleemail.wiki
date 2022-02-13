# Untangling the MorseCode InputMethod

The MorseCode InputMethod is our most complete (and currently only) input method, so understanding it's implementation is critical if you wish to implement a custom controller.

## <a name="overview"></a> 30,000ft View

To do...

• If period of time between opeing and closing swtich > PHRASE_FINISHED_THRESHOLD : convert moresePhrase to char, reset moresePhrase, input MORSE_CHAR at index 0

• If period of time between opening and closing switch > WORD_FINISHED_THRESHOLD : add space to message

• Message sent if timeout reached or character limit reached