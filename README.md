# DailyPositive – Legal Pages

Deploy these pages to GitHub Pages so App Store Connect can link to them.

## Steps

1. **Create a new GitHub repository** named: `dailypositive-legal`

2. **Upload all files** from this `/legal/` folder:
   - `index.html`
   - `privacy-policy.html`
   - `terms-of-use.html`
   - `README.md`

3. **Enable GitHub Pages**:
   - Go to your repo → Settings → Pages
   - Source: **Deploy from a branch**
   - Branch: `main` / `master`, folder: `/ (root)`
   - Click Save

4. **Your pages will be live at** (replace `YOUR_USERNAME`):
   ```
   https://YOUR_USERNAME.github.io/dailypositive-legal/
   https://YOUR_USERNAME.github.io/dailypositive-legal/privacy-policy.html
   https://YOUR_USERNAME.github.io/dailypositive-legal/terms-of-use.html
   ```

5. **Add URLs in App Store Connect**:
   - App Store Connect → Your App → App Information
   - **Privacy Policy URL** → paste the privacy-policy.html URL
   - App Store Connect → Subscriptions → Your subscription → Terms of Use URL

## Contact
Developer: Amirlan Timuruly  
Email: amirlantimuruly363@gmail.com
