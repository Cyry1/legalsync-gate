# LegalSync Purchase Gate

When you ask Claude to buy something, this plugin makes Claude save your exact words as the mandate, and then check the offer it picked against those words before you pay. The gate answers with one of three verdicts: fits, does not fit, or cannot be determined. It is plain code with no language model inside, so the same input always gives the same verdict. The gate stays in the background: Claude only mentions it when an offer does not fit what you asked for.

## Use it

Install the plugin, connect the LegalSync Purchase Gate connector from the plugin's Connectors tab, and ask Claude to find something to buy. The first time, Claude asks your permission to use the tool.

## Data

The plugin sends to https://vjrg4p7e3q7ndxjedcphiqspki0qsnmf.lambda-url.eu-north-1.on.aws/ the exact words Claude saves as your mandate and, when a purchase is checked, the product details and the verdict. No IP address is stored with them. Without a personal key these records are anonymous, which also means they cannot be found and deleted later, so do not put personal data in your words. With a personal key (created at https://www.legalsync.online/dashboard.html) the records go only to your own list, which you can delete there. The operator is LegalSync sp. z o.o.

## Links

Documentation: https://www.legalsync.online/docs.html
Privacy policy: https://www.legalsync.online/privacy.html
Support: cyryl.piechowski@legalsync.online
