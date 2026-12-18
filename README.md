# Temple booking · Payment reconciliation

How much rent remains after a customer pays an advance and a second instalment? This offline example isolates one calculation from my booking management project.

![Illustrated calculation showing due, settled and credit states](preview.gif)

**[Download the demo](index.html)** using GitHub’s Download raw file button and open it in a browser. No installation, login or network access is required.

| Try this | Expected result |
| --- | --- |
| ₹2,000 rent, ₹500 advance, ₹1,000 extra | ₹500 due |
| Change the extra payment to ₹1,500 | Settled |
| Change the extra payment to ₹1,600 | ₹100 credit |
| Clear a field | Validation message |

[View mobile screenshot](mobile.png) · Checked in Chromium at 360 px and 1100 px for balance, credit, settlement, invalid input and reset. No external requests were observed.

## Implementation

The demo uses plain HTML, CSS and JavaScript. Native numeric inputs constrain the values. Each change recalculates the result and announces it through a live output. Reset restores the example.

The private application uses React, TypeScript and Supabase for space reservations, booking history and payments. This sample uses fictional figures and contains no backend, authentication or persistent storage.

Built by [Keval Rathod](https://github.com/Keval12-lab).
