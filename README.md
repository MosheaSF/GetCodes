# GetCodes
Get Material and Template Codes

## Overview
A simple web interface with two autocomplete dropdown inputs for fetching Material Codes and Template Codes from API endpoints.

## Features
- **Material Code Dropdown**: Autocomplete input that fetches from `GetMaterialCodes` endpoint
- **Template Code Dropdown**: Autocomplete input that fetches from `GetTemplateCodes` endpoint
- **Responsive Design**: Works on desktop and mobile devices
- **Real-time Search**: As you type, results are fetched and displayed
- **Keyboard Navigation**: Use arrow keys to navigate, Enter to select, Escape to close
- **Debounced Input**: Reduces API calls by waiting 300ms after typing stops

## Usage

### Opening the Application
Simply open `index.html` in a web browser:
```bash
# Option 1: Double-click the index.html file
# Option 2: Serve it with a simple HTTP server
python3 -m http.server 8000
# Then navigate to http://localhost:8000
```

### Using the Dropdowns
1. Click on either the "Material Code" or "Template Code" input field
2. Start typing to search (e.g., "BOND", "AAA", "ECOM")
3. A dropdown will appear with matching results
4. Use mouse or keyboard (↑/↓ arrows, Enter) to select an item
5. The selected value will be displayed below the input

## API Endpoints
The application connects to:
- **Material Codes**: `https://sandbox.strategicfactory.com/home/GetMaterialCodes?term=<SEARCH_TERM>&token=<YOUR_TOKEN>`
- **Template Codes**: `https://sandbox.strategicfactory.com/home/GetTemplateCodes?term=<SEARCH_TERM>&token=<YOUR_TOKEN>`

**Note**: The default token in the code is a sandbox/demo token. Replace it with your own token if needed by editing the `TOKEN` constant at the top of the JavaScript section in `index.html`.

Both endpoints return JSON in the format:
```json
{
  "success": true,
  "items": ["item1", "item2", "..."]
}
```

## Technical Details
- Pure HTML, CSS, and JavaScript (no dependencies)
- Vanilla JavaScript with ES6 classes
- Responsive CSS Grid layout
- Fetch API for AJAX requests
- Abort Controller for request cancellation

## Note on CORS
If you encounter CORS errors when testing locally, the API server needs to include proper CORS headers (`Access-Control-Allow-Origin`) to allow browser requests from your domain. The application code is correct and will work when deployed to an allowed domain or when the API is configured to accept requests from your origin.
