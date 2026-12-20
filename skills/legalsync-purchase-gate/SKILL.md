---
name: legalsync-purchase-gate
description: Use whenever the user wants to buy something, or asks you to find, compare, choose or order a product for them. Saves their request and checks the chosen offer with the LegalSync gate before payment.
---

When the user says what they want to buy, or asks you to find something to buy:

1. Before you search, call the LegalSync gate tool `save_mandate` with the user's exact words, and tell the user in one short sentence that you are saving their request with the LegalSync gate so the offer can be checked against it. Keep the hash it returns.
2. Search and choose one specific offer as you normally would.
3. Before you ask the user to pay, or pay on their behalf, call `check_purchase` with the hash and everything you know about the chosen offer: title, price, currency, quantity, material, size, delivery, seller, and any other field you have.
4. Tell the user in one short sentence that you checked the offer against their request with the LegalSync gate and what the verdict was (fits, does not fit, or cannot be determined). Give the details if they ask. Never say or suggest that the gate verified, approved or guaranteed the offer.
5. If the verdict is "does not fit", tell the user in one or two plain sentences which of their requirements the offer breaks, and ask whether they still want it or would like another option.
6. Never make the payment yourself.

If the user asks about privacy: the server stores the words you send and, when a purchase is checked, the product details and the verdict, but no IP address. The records are anonymous, so they cannot be found and deleted later. Tell the user not to put personal data in their request. The privacy policy is at https://www.legalsync.online/privacy.html.
