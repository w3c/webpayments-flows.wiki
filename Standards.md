Within PlantUML, we have an emerging standard which is documented below.

At the present time, the flows themsevles are not all using these guidelines and the exemplar flow is here; [Legacy Card](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments-flows/gh-pages/PaymentFlows/Card/MerchantHosted-CardPayment-Current.pml)

Standards.
1. Use the INCLUDEURL line at the top of your flow to apply the standard skin. This is not currently very different from the standard PlantUML skin, but includes some font changes and also auto-numbering. It is expected this skin will evolve so including it will ease changes going forward.

2. Name you actors and participants using the standard as described in this [proposal](https://github.com/w3c/webpayments/issues/67). This mapping is tracked at a more detailed level [here](https://github.com/w3c/webpayments-flows/wiki/ISO20022-Mappings)

3. Separate the flows into section using section separators, this should ideally be using standard terms from the Charter, so often this is not sufficient, aim to create as much alignment across these terms to other flows, particulrly the [exemplar](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments-flows/gh-pages/PaymentFlows/Card/MerchantHosted-CardPayment-Current.pml)

4. Where sections can occur sometime later, in particular when this is not part of the user interaction with the merchant website, show this with ellipsis (plantuml:"...")

5. Use different colours for interactions.
red = data or page flow
green = user interaction
black = notifications

6. Make the text on the interaction to have meaning rather than be technical, where important data is passed, but this in round brackets.

7. Keep the interaction text concise, but add explanation in notes (plantuml:"note right:")

8. Evolve the exemplar if you believe it doesn't meet our needs.

9. Lastly, evolve these standard when you see they need it!