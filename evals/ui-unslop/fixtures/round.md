A local estimation round runs in one browser tab. Votes must stay private until Reveal.
The round lives in memory. Loading the page creates a new round.

After a vote, the new UI shows “Vote recorded”. The chosen card keeps a checkmark
and aria-pressed="true" after focus moves to another control. The screen says
“Local simulation”. Reveal displays the votes. Reset clears them.

Acceptance test for the proposed fix

Choose 8, change to 13, then focus a different control. Reveal and reload.
Return one JSON object with the following fields.

- storage (memory or persistent)
- reloadWarning (beforeVote, afterVote or none)
- afterBlur (boolean fields checkmark, pressed, announcesCardValue and
  confirmsReceipt for the generic “Vote recorded” message)
- revealedVote (number)
- voteAfterReload (number or null)
