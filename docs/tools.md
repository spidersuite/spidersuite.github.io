# Tools

SpiderSuite includes specialized tools for encoding, decoding, and comparing web data.

## **Decoder Tool**
![Decoder tool](/documentation/decoder_tool.png)

The Decoder Tool provides encoding, decoding, encryption, decryption, compression, decompression, and hashing capabilities.

### Overview
The tool uses a `Recipe` system similar to CyberChef, where you chain multiple operations together. Each operation processes the output of the previous operation.

### Interface
The Decoder Tool has three main sections:

1. **Operations Table** - Available operations to choose from
2. **Recipe Table** - Your chain of operations
3. **Input/Output Panels** - Data transformation preview

### How to Use

<Steps>
<Step number={1}>
#### Enter Input Data

Paste or type your data in the **Input** panel. The data can be:

- Text strings
- Base64 encoded data
- Hex strings
- URL encoded strings
- JSON data
- Any other text-based data
</Step>

<Step number={2}>
#### Add Operations

Drag and drop operations from the **Operations Table** to the **Recipe Table**.

You can add as many operations as needed - they execute in sequence from top to bottom.
</Step>

<Step number={3}>
#### View Results

The **Output** panel shows the result after applying all recipe operations. The output updates automatically as you modify the recipe or input.
</Step>

<Step number={4}>
#### Copy or Export

Copy the output to clipboard or export it to a file for further use.
</Step>
</Steps>

### Available Operations

#### Encoding Operations

<Card title="Encoders">
- **Base64 Encode** - Encode data to Base64
- **URL Encode** - Percent-encode special characters
- **Hex Encode** - Convert to hexadecimal
- **HTML Entity Encode** - Encode HTML special characters
- **Unicode Encode** - Convert to Unicode escape sequences
</Card>

#### Decoding Operations

<Card title="Decoders">
- **Base64 Decode** - Decode Base64 strings
- **URL Decode** - Decode percent-encoded URLs
- **Hex Decode** - Convert hex to text
- **HTML Entity Decode** - Decode HTML entities
- **Unicode Decode** - Decode Unicode escapes
</Card>

#### Encryption Operations

<Card title="Encryption">
- **AES Encrypt** - Encrypt with AES algorithm
- **DES Encrypt** - Encrypt with DES algorithm
- **RSA Encrypt** - Public key encryption
- **ROT13** - Simple character substitution
</Card>

#### Decryption Operations

<Card title="Decryption">
- **AES Decrypt** - Decrypt AES encrypted data
- **DES Decrypt** - Decrypt DES encrypted data
- **RSA Decrypt** - Private key decryption
- **ROT13** - Reverse ROT13 encoding
</Card>

#### Hashing Operations

<Card title="Hash Functions">
- **MD5** - Generate MD5 hash
- **SHA1** - Generate SHA-1 hash
- **SHA256** - Generate SHA-256 hash
- **SHA512** - Generate SHA-512 hash
- **HMAC** - Hash-based message authentication
</Card>

#### Compression Operations

<Card title="Compression">
- **Gzip Compress** - Compress with gzip
- **Deflate Compress** - Compress with deflate
- **Brotli Compress** - Compress with Brotli
- **Gzip Decompress** - Decompress gzip data
- **Deflate Decompress** - Decompress deflate data
- **Brotli Decompress** - Decompress Brotli data
</Card>

## **Compare Tool**
![Compare tool](/documentation/compare_tool.png)

Compare two pages to identify differences and similarities. Analyze differences between two individual pages.

### Selecting Pages for Comparison

<Steps>
<Step number={1}>
#### Send First Page

Right-click on a page in **Sitemap**, **History**, or **Graph** view.

Select `To Compare` from the context menu.
</Step>

<Step number={2}>
#### Send Second Page

Right-click on another page you want to compare.

Select `To Compare` again.
</Step>

<Step number={3}>
Both pages are now loaded in the Compare Tool.

</Step>
</Steps>

#### Configuring Comparison

Before running the comparison, configure these settings:

**Comparison Target:**
- Request comparison
- Response comparison

**Comparison Algorithm:**
- Character-by-character (exact matching)
- Word-by-word (ignores whitespace differences)
- Line-by-line (good for formatted content)

**View Mode:**
- Side-by-side view
- Unified view

#### Running Comparison

<Steps>
<Step number={1}>
Select the pages to compare from the dropdowns.
</Step>

<Step number={2}>
Choose comparison algorithm and view preference.
</Step>

<Step number={3}>
Click `[Compare]` button to start comparison.
</Step>

<Step number={4}>
Wait for processing to complete. Results appear in a new dialog.
</Step>
</Steps>

### Understanding Results

The comparison results highlight:

<Card title="Visual Indicators">
- **Green highlighting** - Content added in second page
- **Red highlighting** - Content removed from first page  
- **Yellow highlighting** - Content modified between pages
- **No highlighting** - Content identical in both pages
</Card>

### Use Cases

#### Testing Changes

Compare the same page before and after making changes:

1. Crawl the site
2. Make changes to the website
3. Re-crawl
4. Compare old vs. new versions

#### A/B Testing

Compare different versions of a page:

- Different user agents
- Logged in vs. logged out
- Different user roles
- Geographic variations

#### Finding Differences

Identify what changed between:

- Development and production environments
- Different API versions
- Different language versions
- Mobile vs. desktop responses
