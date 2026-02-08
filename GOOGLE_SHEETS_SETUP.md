# Google Sheets Product Management Setup

## Your Website is Ready! 🎉

Your website now supports fetching products from Google Sheets. Follow these steps to set it up:

---

## Step 1: Create Your Google Sheet

1. Go to [Google Sheets](https://sheets.google.com)
2. Create a new spreadsheet named **"Sri Vinayaga Traders Products"**
3. Add these headers in Row 1:

| A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| id | name | price | originalPrice | unit | category | image | inStock | description | badge | bestseller |

4. Fill your products starting from Row 2:

**Example rows:**
| id | name | price | originalPrice | unit | category | image | inStock | description | badge | bestseller |
|----|------|-------|---------------|------|----------|-------|---------|-------------|-------|------------|
| 1 | Ponni Rice | 55 | 60 | kg | rice | https://images.unsplash.com/photo-1586201375761-83865001e31c?w=400 | TRUE | Premium quality Ponni rice | Best Seller | TRUE |
| 2 | Toor Dal | 140 | 150 | kg | dals | https://images.unsplash.com/photo-1585996952516-e4d8d1f8edc1?w=400 | TRUE | Fresh Toor Dal | | FALSE |
| 3 | Red Chilli Powder | 300 | | kg | spices | https://images.unsplash.com/photo-1583119022894-919a68a3d0e3?w=400 | TRUE | Pure red chilli powder | Hot | TRUE |

### Column Descriptions:
- **id**: Unique number for each product (1, 2, 3...)
- **name**: Product name
- **price**: Current selling price (number only, no ₹ symbol)
- **originalPrice**: Original price for showing discount (leave empty if no discount)
- **unit**: kg, g, pc, ltr, ml, pack
- **category**: rice, dals, spices, flours, oils, nuts, sugar, toiletries, snacks
- **image**: Image URL (use Unsplash/Pexels URLs or your own hosted images)
- **inStock**: TRUE or FALSE
- **description**: Short product description (optional)
- **badge**: Badge text like "Best Seller", "New", "Hot" (optional)
- **bestseller**: TRUE or FALSE (shows in Best Sellers section on home page)

---

## Step 2: Create the Apps Script API

1. In your Google Sheet, go to **Extensions → Apps Script**
2. Delete any existing code
3. Paste this code:

```javascript
function doGet() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = sheet.getDataRange().getValues();
  var headers = data[0];
  var jsonData = [];
  
  for (var i = 1; i < data.length; i++) {
    var row = data[i];
    if (row[0] === '' || row[0] === null) continue;
    
    var obj = {};
    for (var j = 0; j < headers.length; j++) {
      var header = headers[j];
      var value = row[j];
      
      if (header === 'price' || header === 'originalPrice' || header === 'id') {
        obj[header] = Number(value);
      } else if (header === 'inStock' || header === 'bestseller') {
        obj[header] = value === true || value === 'TRUE' || value === 'true';
      } else {
        obj[header] = value;
      }
    }
    jsonData.push(obj);
  }
  
  return ContentService
    .createTextOutput(JSON.stringify(jsonData))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Click **Save** (💾 icon)
5. Click **Deploy → New deployment**
6. Click the gear icon ⚙️ and select **Web app**
7. Set:
   - **Description**: Product API
   - **Execute as**: Me
   - **Who has access**: Anyone
8. Click **Deploy**
9. Click **Authorize access** and allow permissions
10. **Copy the Web App URL** (looks like: `https://script.google.com/macros/s/ABC.../exec`)

---

## Step 3: Add Your URL to the Website

1. Open file: `src/context/ProductContext.jsx`
2. Find this line (around line 8):
   ```javascript
   const GOOGLE_SHEET_URL = 'YOUR_GOOGLE_SHEET_URL_HERE';
   ```
3. Replace `YOUR_GOOGLE_SHEET_URL_HERE` with your Web App URL:
   ```javascript
   const GOOGLE_SHEET_URL = 'https://script.google.com/macros/s/YOUR_ACTUAL_URL/exec';
   ```
4. Save the file
5. Redeploy your website to Vercel

---

## How to Update Products

### Change Price:
1. Open Google Sheet
2. Find the product row
3. Change the price number
4. Done! Website updates automatically

### Mark Out of Stock:
1. Find the product row
2. Change `inStock` from TRUE to FALSE
3. Done!

### Add New Product:
1. Add a new row at the bottom
2. Fill in all columns
3. Done!

### Run a Sale:
1. Update `price` to sale price
2. Put original price in `originalPrice` column
3. Website will show the discount automatically

---

## Updating the Apps Script

If you update the Apps Script code, you need to create a **new deployment**:
1. Go to Deploy → Manage deployments
2. Click the pencil icon to edit
3. Select "New version"
4. Click Deploy

---

## Troubleshooting

**Products not updating?**
- Make sure the Google Sheet URL is correct
- Check if Apps Script is deployed as "Anyone can access"
- Wait 5 minutes (products refresh every 5 minutes)
- Hard refresh the website (Ctrl+Shift+R)

**Getting errors?**
- Check the browser console (F12 → Console)
- Verify your Google Sheet has all required columns
- Make sure column headers match exactly (case-sensitive)

---

## Free Image Hosting Options

For product images, you can use:
1. **Unsplash**: https://unsplash.com (free stock photos)
2. **Pexels**: https://pexels.com (free stock photos)
3. **ImgBB**: https://imgbb.com (upload your own images, free)
4. **Cloudinary**: https://cloudinary.com (free tier available)

---

## Support

Your website will now:
✅ Fetch products from Google Sheets
✅ Auto-refresh every 5 minutes
✅ Fall back to local data if sheet is unavailable
✅ Show loading states while fetching

Happy selling! 🛒
