# Nitrogen Credit Calculator

Net nitrogen application rate after soybean, manure, and irrigation credits, with credit savings.

**Live calculator:** https://theyieldgrid.com/nitrogen-credit-calculator/

## Formula

`Net N rate = max(0, Gross N target - Previous crop credit - Manure credit - Irrigation credit)`

Credits stack against the gross target, and the net application rate never drops below zero.

## Example

- Gross nitrogen target: 180 lb N/acre
- Previous crop: soybeans (40 lb N/acre credit)
- Manure and irrigation credits: none
- **Net application rate: 180 - 40 = 140 lb N/acre**
- Credit value at $0.60/lb N: $24.00/acre saved

## Notes

- Corn following soybeans carries a standard 40 lb N/acre credit.
- Manure credit is capped at the gross target so a heavy application cannot drive the rate negative.
- Irrigation water credit is derived from nitrate concentration and applied water depth.
