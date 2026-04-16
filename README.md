# æ¸…æ¾„ç™½å·è¦³å…‰ã—ãŠã‚Š

ã“ã®ãƒ•ã‚©ãƒ«ãƒ€ã«ã¯ã€å…¬é–‹ç”¨ã®é™çš„ãƒšãƒ¼ã‚¸ `index.html` ãŒå…¥ã£ã¦ã„ã¾ã™ã€‚

## ã™ãä½¿ãˆã‚‹ãƒ‡ãƒ—ãƒ­ã‚¤æ–¹æ³•

### 1. GitHub Pages

1. GitHub CLI ã§ãƒ­ã‚°ã‚¤ãƒ³:
   ```powershell
   gh auth login
   ```
2. ãƒ•ã‚©ãƒ«ãƒ€ã«ç§»å‹•:
   ```powershell
   cd C:\Users\sotaw\kiyosumi-itinerary
   ```
3. ãƒªãƒã‚¸ãƒˆãƒªã‚’ä½œæˆã—ã¦å…¬é–‹:
   ```powershell
   git init
   git add .
   git commit -m "Deploy itinerary"
   gh repo create kiyosumi-itinerary --public --source=. --remote=origin --push
   ```
4. GitHub ãƒšãƒ¼ã‚¸å…¬é–‹è¨­å®šã‚’ `main` ãƒ–ãƒ©ãƒ³ãƒã«ã—ã¦ã€å…¬é–‹ URL ã‚’ç¢ºèªã—ã¾ã™ã€‚

### 2. Netlify Drop

1. ãƒ–ãƒ©ã‚¦ã‚¶ã§ https://app.netlify.com/drop ã‚’é–‹ã
2. ã“ã®ãƒ•ã‚©ãƒ«ãƒ€ `kiyosumi-itinerary` ã‚’ã‚¢ãƒƒãƒ—ãƒ­ãƒ¼ãƒ‰ã™ã‚‹
3. è¡¨ç¤ºã•ã‚ŒãŸ URL ã§å…¬é–‹ã•ã‚Œã¾ã™

### 3. Vercel

1. https://vercel.com/new ã«ã‚¢ã‚¯ã‚»ã‚¹
2. `kiyosumi-itinerary` ãƒ•ã‚©ãƒ«ãƒ€ã‚’ãƒ‡ãƒ—ãƒ­ã‚¤å¯¾è±¡ã«ã™ã‚‹
3. è‡ªå‹•ã§ URL ãŒç”Ÿæˆã•ã‚Œã¾ã™

## ã“ã“ã§å®Œäº†

- `C:\Users\sotaw\kiyosumi-itinerary\index.html`
- `C:\Users\sotaw\kiyosumi-itinerary\README.md`

> ãªãŠã€GitHub CLI ã¯èªè¨¼ãƒˆãƒ¼ã‚¯ãƒ³ãŒç„¡åŠ¹ã«ãªã£ã¦ã„ã‚‹ãŸã‚ã€ç¾åœ¨ã“ã®ç’°å¢ƒã‹ã‚‰ç›´æ¥å…¬é–‹ã¯å®Œäº†ã§ãã¾ã›ã‚“ã€‚`gh auth login` ã‚’å®Ÿè¡Œã—ã¦ã‹ã‚‰å†åº¦å…¬é–‹ã§ãã¾ã™ã€‚
## ƒ[ƒJƒ‹ƒŠƒ|ƒWƒgƒŠ‚ªì¬‚³‚ê‚Ü‚µ‚½
- ‚±‚ÌƒtƒHƒ‹ƒ_‚Í‚·‚Å‚É Git ŠÇ—‚³‚ê‚Ä‚¢‚Ü‚·B
- git status ‚ÍƒNƒŠ[ƒ“‚Å‚·B

## GitHub ‚ÖƒAƒbƒvƒ[ƒh‚·‚éè‡
1. GitHub ‚ÅV‚µ‚¢ƒŠƒ|ƒWƒgƒŠ‚ğì¬‚·‚éB
2. ƒŠƒ‚[ƒg‚ğ’Ç‰Á‚·‚é:
   git remote add origin https://github.com/<‚ ‚È‚½‚Ìƒ†[ƒU[–¼>/kiyosumi-itinerary.git
3. ƒvƒbƒVƒ…‚·‚é:
   git push -u origin master 

## Vercel ‚Åg‚¤•û–@
- GitHub ƒŠƒ|ƒWƒgƒŠ‚ª—pˆÓ‚Å‚«‚ê‚ÎAVercel ‚Ì Import Project ‚©‚ç˜AŒg‚Å‚«‚Ü‚·B
- ‚à‚µ‚­‚ÍAƒtƒHƒ‹ƒ_‚ğ’¼Ú Vercel ‚ÉƒAƒbƒvƒ[ƒh‚µ‚ÄŒöŠJ‚Å‚«‚Ü‚·B
