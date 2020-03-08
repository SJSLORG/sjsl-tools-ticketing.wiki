# Ticketing Requirements

## Use Cases
1. Team Representative gets their ticket from the Team List with QR Code Generator Page OR request to send to e-mail?
    1. Export list of teams, QR Code generator can use querystring of club id, team id
    1. Controller will generate a QR code and return a page to email or print.
    1. Page will have Apple Wallet and Google Pay options, hide on print
1. League Representative can scan tickets or digital pass
    1. Record scan timestamp, match club
    1. Call to ticket service
1. Use can view Club / Team tracker view
    1. View real time updates during the meeting
    1. Color code for viewability