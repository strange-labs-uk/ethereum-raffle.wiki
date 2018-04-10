# Welcome to the ethereum-raffle white-paper.

Features:
- Miners, contract owners and players alone cannot influence the outcome.
- Contract owner publishes a publicly encrypted entropy which is only revealed after raffle is complete.
- Participants submit their own entropy each time they purchase a ticket.
- Winner is determined from a combination of player generated entropy, contract owner entropy and block hash of the last ticket purchased.

What else:
- Players can refund themselves while the raffle is still active by paying mining fee.
- Raffle can only choose a winner when there are more than `minPlayers` else all players are refunded.