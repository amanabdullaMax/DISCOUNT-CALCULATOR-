# DISCOUNT-CALCULATOR-

A small single-file web page built with plain HTML, CSS, and JavaScript to check how much money you save during a sale and what the final price comes out to. You enter the starting price and discount percentage, add an optional tax percentage if you want, and hit calculate to see the breakdown.

 What it is 
- Type in the original price and discount % to see how much gets cut off
- Check the price right after the discount is applied
- Add an optional tax % if tax applies on top of the discounted price
- Hit Clear whenever you want to wipe the boxes and start over


 Calculation Breakdown
- Discount amount = price * (discount / 100)
- Price after discount = price - discount amount
- Tax amount = price after discount * (tax / 100)
- Final price = price after discount + tax amount (or just the discounted price if tax is left blank or 0)
