# WON --- Private Rooms

WON is a browser-based, multiplayer card game with private rooms,
customizable house rules, optional computer-controlled bots, and in-game
chat. One player hosts a room and controls the game session; friends
join with a room code or invite link.

## Contents

-   [Getting started](#getting-started)
-   [Joining a room](#joining-a-room)
-   [Bots](#bots)
-   [WON calls and catching](#won-calls-and-catching)
-   [House rules](#house-rules)
-   [Targeted penalty turn order](#targeted-penalty-turn-order)
-   [Chat, sound, and player names](#chat-sound-and-player-names)
-   [Connection modes](#connection-modes)
-   [Technical notes](#technical-notes)

## Getting started

WON is a single-page HTML application. No package installation or build
step is required.

1.  Put the game file (for example, `won_bots.html`) on a static web
    host, or serve it locally during development.
2.  Open the page in a modern browser.
3.  Enter a display name (up to 16 characters).
4.  Choose a connection type. **Auto** is the recommended choice for
    online play.
5.  Select **Host a game** to create a room.
6.  Share the room code or invite link with friends.
7.  In the lobby, configure the house rules and add any bots you want,
    then select **Start game**.

For friends to join from other devices, the page needs to be available
at a shared HTTP or HTTPS address. A `file://` link to a local file is
not a shareable invite link. Online connection modes also need internet
access to reach their signaling, relay, or script-CDN services.

## Joining a room

1.  Open the same hosted WON page.
2.  Enter your display name.
3.  Choose **Join a game**.
4.  Paste the host's room code or invite link.
5.  Select **Connect to room**.

A direct invite link can pre-fill the room information, but you can
still change your name before connecting. Once in the lobby, use **Your
display name** and **Change name** to rename yourself. Names are limited
to 16 characters.

The room host must remain connected for the game to continue. The host's
browser is authoritative for turns, hands, bot decisions, and room
state; closing the host page ends the room.

## Bots

The host can add bots from the lobby. Each bot has its own name and
difficulty, and bots take approximately one second to act when their
turn comes around. Bots do not use a human player slot in the
room-capacity setting.

### Difficulty levels

  -------------------------------------------------------------------------
  Difficulty      General          Calls WON when down Catches a missed WON
                  behaviour                to one card                 call
  --------------- --------------- -------------------- --------------------
  Easy            More random and           72% chance           85% chance
                  less tactical                        

  Normal          More consistent           90% chance           96% chance
                  card choices                         

  Hard            Prioritizes              100% chance          100% chance
                  useful action                        
                  cards and                            
                  opponents close                      
                  to winning                           
  -------------------------------------------------------------------------

Bot decisions use the bot's own hand and public game information, such
as other players' card counts. The game sends each human player only
their own hand; other players' actual cards are hidden.

### Bot options

These options are configured in the lobby:

-   **Track obvious card information** --- enables limited deductions
    from public actions. It is not a complete tracker of other players'
    hands.
-   **Varied reactions** --- allows bots to occasionally comment on
    plays, draws, passes, swaps, and other events. Normal turn comments
    are deliberately uncommon.
-   **Random chatter every 10 seconds** --- enables occasional
    unsolicited chat messages. Each 10-second check has a 22% chance of
    producing a message.
-   **Allow stronger profanity when interrupted** --- enables
    stronger-language reactions when a bot is hit by an interruption
    such as a penalty, skip, or reverse.

Bots also react to events such as winning, being caught, and having to
take a stacked penalty. Reaction frequency varies by difficulty. The
host can turn reactions, chatter, and stronger interruption language on
or off in the lobby.

## WON calls and catching

The game uses **WON!** as its one-card call. When a player is down to
one card, they should call **WON!**. If the **Enforce WON! penalty**
house rule is enabled, another player can catch someone who has one card
and has not called WON. The default penalty is two cards, and the host
can set it from one to ten cards.

Bots attempt to catch missed calls after a short 650 ms grace period.
Their catch chance depends on difficulty (see the table above). Only one
bot applies the catch penalty for a given missed call.

## House rules

The host can configure the rules in the lobby. The default settings are
shown below; optional custom cards are disabled unless enabled.

### General rules

  -----------------------------------------------------------------------
  Setting                 Default                 Description
  ----------------------- ----------------------- -----------------------
  Starting cards          7                       Number of cards dealt
                                                  to each player.

  Max players             4                       Room capacity for human
                                                  players, from 2 to 8.
                                                  Bots do not use these
                                                  slots.

  Allow duplicate cards   Off                     Allows identical
                                                  color-and-value cards
                                                  to be played together.

  Same value, any color   Off                     Allows cards with the
                                                  same value to be played
                                                  together, even when
                                                  their colors differ.

  0--7 Rule               Off                     A 0 rotates all hands.
                                                  A 7 lets the player
                                                  swap hands with
                                                  someone; playing
                                                  multiple 7s can allow
                                                  skipping the swap.

  Draw until playable     Off                     Automatically draws at
                                                  half-second intervals
                                                  until a playable card
                                                  is found, then plays
                                                  it.

  Stack +2 / +4           On                      Allows draw penalties
                                                  to stack. Targeted
                                                  penalty cards have
                                                  additional countering
                                                  restrictions.

  Skip turn when +'ed     On                      Skips the affected
                                                  player's turn after
                                                  they take a
                                                  non-targeted stacked
                                                  penalty.

  Allow +4 anytime        Off                     Allows a Wild +4 even
                                                  when the player has a
                                                  card matching the
                                                  active color.

  Enforce WON! penalty    On                      Enables the penalty for
                                                  not calling WON before
                                                  being caught.

  WON! catch penalty      2                       Number of cards drawn
                                                  when caught;
                                                  configurable from 1 to
                                                  10.

  Allow voluntary pass    Off                     Allows a player to end
                                                  their turn without
                                                  playing or drawing.

  Match end condition     First winner            Ends after the first
                                                  player wins. Other
                                                  choices are Top X
                                                  finish and Until all
                                                  finish.

  Top X winners           2                       Number of winners
                                                  required when the Top X
                                                  finish condition is
                                                  selected.
  -----------------------------------------------------------------------

### Custom cards

  -----------------------------------------------------------------------
  Card option             Default                 Effect
  ----------------------- ----------------------- -----------------------
  Target +2               Off                     Lets the player choose
                                                  another player to
                                                  receive a +2 penalty.
                                                  The card can be
                                                  configured as colored
                                                  cards or all-wild
                                                  cards.

  Target +4               Off                     Lets the player choose
                                                  another player to
                                                  receive a Wild +4
                                                  penalty.

  Draw Until              Off                     The next player draws
                                                  until they get the
                                                  active color or a Wild,
                                                  then can play the drawn
                                                  card or pass.

  Everyone +2             Off                     Makes every other
                                                  active player draw two
                                                  cards.

  Everyone +4             Off                     Makes every other
                                                  active player draw four
                                                  cards.

  Skip All                Off                     Skips every other
                                                  player, allowing the
                                                  player who used it to
                                                  take another turn.
  -----------------------------------------------------------------------

## Targeted penalty turn order

A targeted penalty does not consume the normal turn that was next after
the attacker.

For example, with four players in order:

1.  Player 1 plays a targeted penalty against Player 4.
2.  Player 4 either takes the penalty or counters it, possibly
    continuing the penalty chain.
3.  When the targeted chain has resolved, Player 2 takes the next normal
    turn.

The same return-to-turn behaviour applies whether the target draws
immediately or counters and extends the chain. In other words, targeting
Player 4 does not make Player 4's position replace Player 2 in the
normal turn order.

## Chat, sound, and player names

-   **Display names:** Set a name before joining and change it later
    from the lobby. Names are limited to 16 characters.
-   **Chat:** Players can open the in-game chat and send messages up to
    200 characters.
-   **Speech bubbles:** Recent chat messages can also appear as bubbles
    around the table.
-   **Sound effects:** Use the **SFX** button in the header to toggle
    game sounds.
-   **Ping:** The interface displays connection status and ping when
    available.

## Connection modes

Choose a connection type before hosting or joining:

  -----------------------------------------------------------------------
  Mode                    How it connects         When to use it
  ----------------------- ----------------------- -----------------------
  Auto                    Tries WebRTC and can    Recommended for most
                          fall back to a          online games.
                          WebSocket-based cloud   
                          relay. Hosts accept     
                          supported connection    
                          paths.                  

  Direct P2P              Uses WebRTC with STUN   Usually fast, but may
                          only.                   fail on restrictive
                                                  networks.

  Relayed WebRTC (TURN)   Routes WebRTC traffic   Useful when direct peer
                          through a TURN relay.   connections cannot be
                                                  established.

  Cloud relay (MQTT)      Uses MQTT over secure   Useful on networks
                          WebSockets; no WebRTC   where WebRTC is
                          is required.            unavailable.

  This device only        Uses browser            Offline testing on one
                          `BroadcastChannel`      device. It does not
                          communication between   connect friends over
                          tabs/windows in the     the internet.
                          same browser.           
  -----------------------------------------------------------------------

Online modes rely on external services and libraries. PeerJS is loaded
from a CDN for WebRTC; the MQTT client is loaded from a CDN when the
MQTT relay is used. The app also uses public STUN/TURN and MQTT relay
infrastructure. Availability can vary if those services are blocked or
offline.

**Privacy note:** Cloud-relay modes send room messages through
third-party relay services. Keep room codes and invite links private. Do
not use a public room code for sensitive conversations or information.

## Technical notes

-   **Single-file app:** The game interface and game logic are contained
    in one HTML file.
-   **Host-authoritative game state:** The host validates actions,
    manages the deck and turns, and runs bot behaviour.
-   **Hidden hands:** Each connected human receives their own hand plus
    public game state; other players' card identities are not included
    in that player's state update.
-   **Temporary rooms:** The game does not require user accounts or a
    persistent database. Room and match state live in the host's browser
    session.
-   **Reconnection:** The app includes reconnect handling for temporary
    disconnects, but a room still depends on the host remaining online.
-   **No build step:** Edit the HTML directly and refresh the page to
    load changes.

------------------------------------------------------------------------

Have fun, and keep the room code among the players you invite.

## AI-assisted development

AI tools were used to assist with parts of the development process, such
as brainstorming, code suggestions, troubleshooting, and debugging. This
project was **not entirely AI-generated**. The developer directed the
project, selected and refined features, integrated changes, and reviewed
and revised the implementation. AI assistance was one part of the
development process, not a replacement for it.
