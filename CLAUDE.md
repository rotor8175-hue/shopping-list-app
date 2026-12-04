# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Shopping List Application** — A simple, lightweight web application for managing shopping lists with an intuitive user interface. Users can add, edit, and delete items with real-time updates and local storage persistence.

## Current Status

✅ **Complete**: Core HTML/CSS/JavaScript structure, item management, local storage integration  
✅ **Features**: Add items, delete items, mark as complete, responsive design  
📋 **Planned**: Backend integration, cloud sync, user accounts, mobile app

---

## Development Environment Setup

### Quick Start

```bash
# No installation required - pure HTML/CSS/JavaScript
# Simply open shopping_list.html in a web browser

# Or serve locally with a simple HTTP server:
python -m http.server 8000
# Then visit: http://localhost:8000/shopping_list.html
```

### Key Files

| File | Purpose |
|------|---------|
| `shopping_list.html` | Main application file (HTML + CSS + JavaScript) |
| `CLAUDE.md` | This file |

---

## Application Architecture

### Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Storage**: Browser LocalStorage API (no backend required)
- **Responsive Design**: Mobile-first CSS with flexbox

### Core Features

1. **Add Items**
   - Input field for item name and quantity
   - Add to list with Enter key or button click

2. **Item Management**
   - Mark items as purchased (checkbox)
   - Edit item details
   - Delete items from list

3. **Data Persistence**
   - Automatic save to LocalStorage
   - Data persists across browser sessions
   - No server required

4. **Responsive UI**
   - Works on desktop and mobile devices
   - Clean, intuitive interface
   - Real-time visual feedback

### File Structure

```
shopping-list-app/
├── shopping_list.html       # Complete application
├── CLAUDE.md                # This file
└── README.md                # User documentation (optional)
```

---

## Usage Guide

### For Users

1. **Open the app**: Open `shopping_list.html` in any web browser
2. **Add items**: Type item name and click "Add" or press Enter
3. **Mark complete**: Click the checkbox next to items to mark as purchased
4. **Delete items**: Click delete button to remove items
5. **Data persistence**: All changes automatically save to your device

### For Developers

**Key JavaScript Functions** (in `shopping_list.html`):

```javascript
// Add a new item
addItem(itemName, quantity);

// Delete an item
deleteItem(itemId);

// Toggle item completion
toggleItemComplete(itemId);

// Save/load from LocalStorage
saveToLocalStorage();
loadFromLocalStorage();
```

---

## LocalStorage Data Structure

```javascript
// Stored key: 'shoppingList'
// Format:
{
  items: [
    {
      id: 1,
      name: "Milk",
      quantity: 2,
      unit: "L",
      completed: false,
      timestamp: 1701687600000
    },
    // ... more items
  ]
}
```

---

## Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ⚠️ LocalStorage requires modern browser (IE11+)

---

## Deployment

### Option 1: Static Hosting (Recommended)
- GitHub Pages
- Netlify
- Vercel
- Any static file host

### Option 2: Local Use
- Save file locally, open in browser
- No server required

---

## Future Enhancements

1. **Cloud Sync**
   - Firebase or similar backend
   - Multi-device synchronization

2. **User Accounts**
   - Authentication system
   - Personal shopping lists
   - Sharing capabilities

3. **Advanced Features**
   - Recipes based on ingredients
   - Price tracking
   - Shopping stores integration
   - Budget management

4. **Mobile App**
   - React Native or Flutter version
   - Offline-first sync

---

## Troubleshooting

### Data not persisting
- Check if LocalStorage is enabled in browser
- Clear browser cache and try again
- Use browser DevTools to inspect LocalStorage

### UI not loading correctly
- Ensure JavaScript is enabled
- Try a different browser
- Clear browser cache

### Mobile display issues
- Check browser zoom level
- Try rotating device
- Use Chrome DevTools to test responsive design

---

## Debugging Tips

### View LocalStorage Data
```javascript
// In browser console:
console.log(JSON.parse(localStorage.getItem('shoppingList')));
```

### Clear All Data
```javascript
// In browser console:
localStorage.clear();
location.reload();
```

### View Console Logs
1. Press F12 to open DevTools
2. Go to Console tab
3. Add debug logs as needed in the HTML file

---

## Security Considerations

- ✅ All data stored locally (no server transmission)
- ✅ No personal information collected
- ✅ No authentication required (local use only)
- ⚠️ Use HTTPS if adding backend features
- ⚠️ Sanitize inputs if adding user accounts

---

## Next Steps

1. **Test the application**
   - Open shopping_list.html in browser
   - Add items and verify persistence
   - Test on different devices

2. **Deploy to GitHub Pages** (optional)
   - Push repository to GitHub
   - Enable GitHub Pages in settings
   - Share public URL

3. **Gather User Feedback**
   - Test with actual users
   - Collect feature requests
   - Identify pain points

4. **Plan Enhancements**
   - Prioritize feature requests
   - Design backend if needed
   - Plan mobile app if required
