Project Handoff: Pickleball Fun

Student: Magtanao
Project: A simple website for pickleball beginners
Live site: https://jahridmagtanao-ai.github.io/Checking_Week4_Magtanao_Finals/index.html
Pages: Home, About, Rules, Gallery, Ask Us

1. Layout
I used Grid for the main layout and cards.
I used Flexbox for the menu and form.
Every page has a header, main content and footer.
2. Design Tokens (Exam Criteria: 12 pts)
Colors: green #177a42, dark green #12633a, yellow #f5d90a, text #1f2a24, white #ffffff
Font: system-ui, with Arial as backup
Spacing: --space-0 to --space-6
How it works: styles use var(), so changing a token in :root updates all pages.
3. Responsive Design (Exam Criteria: 12 pts)
Phone (below 768px): one column
Tablet (768px to 1024px): two columns in main areas
Desktop (above 1024px): content stays centered
No sideways page scrolling from 320px to 1920px
4. Accessibility and Performance (Exam Criteria: 12 pts)
Lighthouse: Accessibility 100, Performance 100, Best Practices 96, SEO 100
Skip link, image alt text and form labels
Easy-to-see keyboard focus and readable colors
The Ask Us form needs an email app to send.

Lighthouse Score Snapshot

5. BEM Classes (Exam Criteria: 12 pts)

Format: block__element--modifier

Header: site-header__logo, site-nav__link--active
Content: section--hero, hero__text, card__title
Media: photo__image, lightbox__panel, video__thumb, audio__player
Table and form: table__cell--head, form__field--area
Footer: site-footer__copy