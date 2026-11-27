Welcome to the scanner-7k2q wiki!


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Device Scanner</h1>
<p>An iPad/iPhone web page for Jim's Plumbing Now that scans barcodes and QR codes and keeps one row per device in the Google Sheet "JPN Device Inventory".</p>
<h2>How it works</h2>
<ul>
<li><strong>Page:</strong> <code>index.html</code>, hosted on GitHub Pages.</li>
<li><strong>Backend:</strong> <code>Code.gs</code>, a Google Apps Script attached to the Google Sheet. It saves rows, uploads label photos to Drive and reads the label text.</li>
<li><strong>Sheet tabs:</strong>
<ul>
<li><code>Devices</code>: technology (iPads, iPhones, GPS, accessories).</li>
<li><code>Tools</code>: power tools and hand tools.</li>
<li><code>Scans</code>: a log of every scan.</li>
</ul>
</li>
</ul>
<p>Do not rename these tabs. The sheet file itself can be renamed freely.</p>
<h2>Using the scanner</h2>
<ol>
<li>Set <strong>Scanned by</strong>, <strong>Location</strong>, <strong>Save to</strong> (Devices or Tools) and <strong>Device type</strong>.</li>
<li>Tap <strong>Start scanning</strong> and scan each barcode on the box, or tap <strong>Add photo of box label</strong> and let it find the codes.</li>
<li>Optional: add <strong>Brand</strong> and <strong>Notes</strong>. Brand and model details fill in from the label photo when left blank.</li>
<li>Tap <strong>Save device</strong>.</li>
</ol>
<p>One row is kept per device. Scanning a device that is already saved updates its row instead of adding a new one.</p>
<h3>Two devices in one box</h3>
<p>If a box holds two devices (for example a GPS tracker and its dash cam), the first serial fills the Serial slot. Other serials wait under <strong>Also on this box</strong>. Tap <strong>Save, then another device from this box</strong>. That saves the first device and starts the next one with the next serial, keeping the photos and brand. Pick the new device type.</p>
<p>If the wrong serial was used, tap <strong>Use as serial</strong> next to the right one.</p>
<h3>Adding details later (like a phone number)</h3>
<p>Use <strong>Add details to a device already saved</strong>. Search by serial, IMEI, asset tag or name, tap the match, add the phone number, then tap <strong>Save device</strong>.</p>
<h2>Columns (Devices and Tools tabs)</h2>

Column | Notes
-- | --
A Device Type | From the dropdown.
B Brand | Typed or read from the label photo.
C Name | Product name.
D Serial | Serial number.
E Part No., F Model No. | Dashed codes like 981-000570 go here.
G Storage, H Color | Apple labels.
I UPC | Product barcode.
J IMEI, K IMEI 2, L Phone Number, M EID | Cellular devices.
N Asset Tag / Other | Tag number or QR code.
O Notes |  
P Scanned By, Q Location |  
R First Saved, S Last Updated |  
T-V Photo 1-3 | Links to the label photos in Drive.
W Device ID | Internal, used to avoid duplicate saves.


<h2>Device types</h2>
<ul>
<li><strong>Devices:</strong> iPad, iPhone, Apple Pencil, Apple Watch, Laptop, Phone (Android), Tablet (other), Keyboard / accessory, GPS Tracker, GPS Dash Cam, Asset tag, Other.</li>
<li><strong>Tools:</strong> Power tool, Hand tool, Other.</li>
</ul>
<p>To change the lists, edit <code>TYPES_BY_LIST</code> in <code>index.html</code>.</p>
<h2>Updating the code</h2>
<ol>
<li><strong>Code.gs:</strong> in Apps Script, paste the new file, then <strong>Deploy &gt; Manage deployments &gt; New version</strong>.</li>
<li><strong>index.html:</strong> commit the new file to the GitHub Pages repository.</li>
<li>After the GPS rename, run <code>renameGpsTypes()</code> once from the Apps Script editor. It renames old "GPS" rows to "GPS Tracker" and "GPS Camera" rows to "GPS Dash Cam".</li>
<li>If the page or script asks for permission, run <code>authorize()</code> once from the Apps Script editor.</li>
<li>Make one save from the scanner. If the sheet layout changed, the Devices tab is reordered automatically and a backup copy named <code>Devices (before reorder ...)</code> is kept.</li>
</ol>
<p>The shared key and web app address are set in <code>SHARED_KEY</code> (Code.gs) and <code>CFG</code> (index.html). Keep them matching, and keep the key out of this wiki.</p>
<h2>Known issues and ideas</h2>
<ul>
<li>Photo links may show as long URLs. <code>fixPhotoLinks()</code> in Code.gs converts existing ones to "Photo 1" style links.</li>
<li>Planned: printable QR asset tags (JPN-0001 style), a master list and dashboard.</li>
<li>Label reading is best for Apple boxes. Other brands are best effort, so check Name and Model on the first few.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>