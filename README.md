# onset - Currency Exchange Rate Calculator

A clean, modern currency exchange rate calculator built with vanilla JavaScript, HTML, and CSS.

## Features

- **Multi-currency Support**: Convert between all global currencies and cryptocurrencies (USD, EUR, GBP, JPY, AUD, CAD, CHF, CNY, INR, MXN, BRL, ZAR)
- **Real-time Conversion**: Automatic conversion as you type or change currencies
- **Currency Swap**: Quick button to swap source and target currencies
- **Exchange Rate Display**: Shows the conversion result and exchange rate
- **Responsive Design**: Fully responsive layout that works on mobile, tablet, and desktop
- **Clean UI**: Modern card-based design with smooth transitions and hover effects
- **Error Handling**: Validates input and handles edge cases gracefully

## Getting Started

### Prerequisites

Any modern web browser (Chrome, Firefox, Safari, Edge)

### Usage

1. Open `index.html` in your web browser
2. Select the source currency from the "From" dropdown
3. Enter the amount you want to convert
4. Select the target currency from the "To" dropdown
5. Click "Convert" or the conversion will happen automatically

**Key Shortcuts:**
- Press **Enter** in the amount field to convert
- Click the **⇆** button to swap currencies

## Project Structure

```
.
├── index.html      # Main HTML file with calculator and JavaScript
├── style.css       # Styling for the calculator card and layout
└── README.md       # This file
```

## Technical Details

- **Mock Exchange Rates**: Currently uses hardcoded realistic exchange rates
- **No Dependencies**: Pure vanilla JavaScript, no external libraries required
- **Modern CSS**: Flexbox layout, CSS animations, and media queries for responsiveness

## Customization

### Update Exchange Rates

To integrate with a real API, modify the `convertCurrency()` function to fetch rates from services like:
- [ExchangeRate API](https://exchangerate-api.com)
- [Fixer.io](https://fixer.io)
- [Open Exchange Rates](https://openexchangerates.org)

### Add More Currencies

Add currency pairs to the `exchangeRates` object and include them in both currency dropdown options.

### Customize Styling

The calculator uses predefined CSS classes from `style.css`. Modify the inline `<style>` tag in `index.html` to change colors, spacing, or layout.

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

Open source and free to use.
# onset
