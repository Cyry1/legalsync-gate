# LegalSync Purchase Gate

When you ask Claude to buy something, this plugin makes Claude save your request as the mandate, and then check the offer it picked against it before you pay. The gate answers with one of three verdicts: fits, does not fit, or cannot be determined. It is plain code with no language model inside, so the same input always gives the same verdict. Claude tells you briefly when it uses the gate and what the verdict was, and gives the details if you ask.

## Use it

Install the plugin, connect the LegalSync Purchase Gate connector from the plugin's Connectors tab, and ask Claude to find something to buy. The first time, Claude asks your permission to use the tool.

## Data

The plugin sends to https://vjrg4p7e3q7ndxjedcphiqspki0qsnmf.lambda-url.eu-north-1.on.aws/ the words of your request that Claude saves as your mandate and, when a purchase is checked, the product details and the verdict. No IP address is stored with them. The records are anonymous, which also means they cannot be found and deleted later, so do not put personal data in your words. A timestamp proof of the hash of your words is requested from public time-stamping authorities, and the hash only, not your words, is sent to them. The operator is LegalSync sp. z o.o.

## Links

Documentation: https://www.legalsync.online/docs.html
Privacy policy: https://www.legalsync.online/privacy.html
Support: cyryl.piechowski@legalsync.online
