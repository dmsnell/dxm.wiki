```
Stack
  -> Feedback `Response: %0.0 s` LastCard.ResponseTime

  - InfoCard `Press the space bar to begin.`
  - InfoCard `Press the **yes** button, if<br />the letter string forms a **word**`
  - InfoCard `Press the **no** button, if<br />the later string does _not_ form a **word**`
  - InfoCard `The following are for practice.`

  - Sequence[ MaskedPrime ]
    - `fine` `EDUL` No
    - `river` `WATER` Yes
    - `tear` `HEEL` Yes
    - `fresh` `WOOVE` No
    - `gold` `SILVER` Yes
    - `supply` `POOTHE` No
    - `self` `SELF` Yes
    - `coffee` `TEA` Yes
    - `prince` `REFUND` Yes
    - `center` `DISPUN` No

  - InfoCard `Practice over. Please continue.`

  - Shuffle Sequence[ MaskedPrime ]
    - `slow` `FAST` Yes
    - `needle` `THREAD` Yes
    - `library` `LIBRARY` Yes
    - `toast` `JAM` Yes
    - `aback` `IMPOL` No
    - `due` `NIM` No
    - `brandy` `INDOW` No
    - `rest` `VAUL` No
    - `on` `OFF` Yes
    - `bacon` `EGGS` Yes
    - `ancient` `ANCIENT` Yes
    - `pencil` `PAPER` Yes
    - `ability` `UMOTION` No
    - `dust` `KELK` No
    - `latin` `THREP` No
    - `sea` `FIM` No
    - `stop` `GO` Yes
    - `bread` `BUTTER` Yes
    - `message` `MESSAGE` Yes
    - `hammer` `NAIL` Yes
    - `active` `DRIDGE` No
    - `eight` `MATIC` No
    - `less` `BREK` No
    - `rattle` `FRETCH` No
    - `above` `BELOW` Yes
    - `church` `PRIEST` Yes
    - `drink` `DRINK` Yes
    - `hand` `FOOT` Yes
    - `add` `SAL` No
    - `front` `HEPER` No
    - `lie` `NUD` No
    - `sense` `BLICTER` No

  - InfoCard `Thank you, that's the end.`

Macro MaskedPrime Prime Target CorrectAnswer
  Sequence -> Duration 600 ms
    - TextCard `⛩` -> Blank
    - TextCard Prime -> Duration 300 ms -> Blank -> Duration 200 ms
    - Tic -> TextCard Target
    - Expecting YesNoAnswer CorrectAnswer
```