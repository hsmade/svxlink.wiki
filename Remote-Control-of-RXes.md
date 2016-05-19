This fork of svxlink supports enabling / disabling of remote RXes. To use this, configure VOTER_PTY under the [Voter] section. This should be the path to the pty that will receive the commands.
Next, to control a specific RX, write the name of the RX followed by :0 for disabled, or :1 for enabled.

The voter:sql_state message is modified to add the following 'squelch' states to indicate the RX status:
  - : squelch open, RX enabled
  - # squelch open, RX disabled
  - _ squelch closed, RX enabled
  - # squelch closed, RX disabled
