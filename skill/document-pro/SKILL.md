---
name: document-pro
version: 1.0.0
description: ææ¡£å¤çæè½ - è®© AI è½å¤è¯»åãè§£æãæå PDFãDOCXãPPT ç­ææ¡£çå³é®ä¿¡æ¯ãå½ç¨æ·è¦æ±åæææ¡£ãæååå®¹ãæ»ç»æ¥åæ¶è§¦åæ­¤æè½ã
---

# Document Pro - ææ¡£å¤çæè½

## æ¦è¿°

èµäº AI å¼ºå¤§çææ¡£å¤çè½åï¼
- PDF è¯»åä¸æå
- Word ææ¡£è§£æ
- PowerPoint æå
- Excel æ°æ®æå
- ææ¡£æ ¼å¼è½¬æ¢

## è§¦ååºæ¯

1. ç¨æ·åéææ¡£å¹¶è¦æ±"åæ"ã"æ»ç»"
2. ç¨æ·è¦æ±"æåææ¡£åå®¹"
3. ç¨æ·è¦æ±"è½¬æ¢æ PDF"
4. ç¨æ·è¯¢é®ææ¡£ä¸­çå·ä½ä¿¡æ¯
5. ç¨æ·è¦æ±"ä»æ¥å/è®ºæä¸­æåè¦ç¹"

## æ¯æçæ ¼å¼

| æ ¼å¼ | è¯»å | åå¥ | å·¥å· |
|------|------|------|------|
| PDF | â | â | pdfplumber, PyPDF2 |
| DOCX | â | â | python-docx |
| PPTX | â | â | python-pptx |
| XLSX | â | â | openpyxl |
| TXT | â | â | åç½® |
| Markdown | â | â | åç½® |

## å·¥å·ä½¿ç¨

### PDF å¤ç

```python
# æåææ¬
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        print(text)

# æåè¡¨æ ¼
with pdfplumber.open("document.pdf") as pdf:
    table = pdf.pages[0].extract_tables()
```

### Word ææ¡£

```python
from docx import Document

doc = Document("document.docx")
for para in doc.paragraphs:
    print(para.text)

# æåè¡¨æ ¼
for table in doc.tables:
    for row in table.rows:
        print([cell.text for cell in row.cells])
```

### PowerPoint

```python
from pptx import Presentation

prs = Presentation("presentation.pptx")
for slide in prs.slides:
    for shape in slide.shapes:
        if shape.has_text_frame:
            print(shape.text)
```

## å·¥ä½æµ

```
1. è¯å«ææ¡£ç±»å â éæ©æ­£ç¡®çå·¥å·
2. è¯»ååå®¹ â æåææ¬ãè¡¨æ ¼ãå¾ç
3. åæä¿¡æ¯ â çè§£ç»æãæåè¦ç¹
4. æ»ç»åç° â ç¨ä¸­ææ»ç»ç»ç¨æ·
```

## è¿é¶åè½

### ææ¡£æè¦
- æåææ¡£ä¸»è¦è§ç¹
- çæç®ç­æè¦
- ååºå³é®è¦ç¹

### è¡¨æ ¼å¤ç
- è¯å«è¡¨æ ¼ç»æ
- æåè¡¨æ ¼æ°æ®
- è½¬æ¢ä¸º CSV/Excel

### å³é®è¯æå
- æ¾åºéè¦åè¯/æ¯è¯­
- è¯å«ä¸»é¢
- æåå³é®ä¿¡æ¯

## è¾åºæ ¼å¼

åç¨æ·åç°ææ¡£æ¶ï¼
- ææ¡£ç±»ååé¡µæ°
- ä¸»è¦åå®¹æè¦
- å³é®è¦ç¹ï¼3-5æ¡ï¼
- å»ºè®®çåç»­æä½

## éå¶

- æ«æç PDF éè¦ OCR
- å¤ææ ¼å¼å¯è½ä¸¢å¤±
- å¾ç/å¾è¡¨æ æ³å®å¨çè§£
