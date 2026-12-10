# GeoLab — Stitch üçün sıfırdan layihə promptu

Bu prompt boş Stitch layihəsində GeoLab saytının dizaynını sıfırdan yaratmaq üçündür. Əvvəlki maketlərə və ekranlara istinad etmir.

## Prompt

```text
Start from a completely blank Stitch project and create a complete, polished, editable website design for GeoLab. Do not reuse, import, restore, edit, or refer to any previous screens, layouts, themes, or code. Create the actual visual screen frames on the canvas, not only a written description or a code/Three.js screen.

GeoLab is an Azerbaijani-language website for exploring geography, learning geographic topics, using maps, and taking geography quizzes. Keep every visible website label and content in Azerbaijani. Do not invent facts, statistics, prices, biographies, awards, map titles, or claims. Where real content has not been supplied, use clearly marked editable placeholder text.

SCREENS TO CREATE FROM SCRATCH
Create one desktop screen and one mobile screen for each of these six pages, for a total of 12 clearly named screen frames:
1. Ana səhifə — Desktop and Mobil
2. Öyrən — Desktop and Mobil
3. Xəritələr — Desktop and Mobil
4. Sınaqlar — Desktop and Mobil
5. Haqqımızda — Desktop and Mobil
6. Əlaqə — Desktop and Mobil

Build all screens in one consistent design system. Desktop screens must use a genuine wide desktop layout; mobile screens must use a narrow phone layout. Do not render desktop screens as narrow mobile columns. Keep each frame separate, complete, and clearly labeled.

NAVIGATION
Use these exact Azerbaijani navigation labels:
“Haqqımızda”, “Öyrən”, “Xəritələr”, “Sınaqlar”, “Əlaqə”.
Show these links in the desktop header. On mobile, use a hamburger menu that opens and closes and contains the same links. Connect prototype navigation and action buttons to their matching screens or sections. Keep public pages accessible without login; do not add payment or sign-up flows.

BRAND AND VISUAL STYLE
Create a modern, trustworthy geography identity that feels engaging to people who want to learn and explore geography. Use Kajabi only as broad inspiration for clear hierarchy, generous whitespace, and well-organized sections. Do not copy its branding, exact layout, or sales-focused content.

Use this palette:
- Deep forest green: #1B3B2B
- Warm off-white / cream: #F4F1E8
- Dark green text: #17382B
- Subtle green border: #2F6A4F
- Muted sand and restrained turquoise as secondary accents

Use a clean, readable sans-serif typeface, consistent spacing, clear heading hierarchy, medium-radius cards, subtle borders, and restrained shadows. Use subtle cartographic details such as topographic contour lines or map-grid marks only as light accents. Avoid clutter and childish styling.

HEADER AND WORDMARK
Use a full-width deep-green header (#1B3B2B) on every desktop and mobile screen. Place a simple globe, latitude-longitude, or map-contour logo beside the “GeoLab” wordmark. Make “GeoLab” prominent and bold, approximately 24px on desktop and 21–22px on mobile. Use white or warm-cream text with strong contrast. On mobile, keep the logo, wordmark, and menu control on one tidy row.

BUTTON SYSTEM
All functional buttons must use a consistent pill-shaped capsule form with fully rounded ends. Use readable labels, comfortable padding, and clear hover, focus, pressed, and disabled states. Ensure mobile buttons are at least 44px high and easy to tap.

The three homepage hero buttons must all be present and use exactly the same style and colors:
- “Öyrənməyə başla”
- “Xəritələrə bax”
- “Sınağa başla”

Use warm-cream fill (#F4F1E8), dark-green text (#17382B), and a subtle green border (#2F6A4F) for all three. Do not make “Öyrənməyə başla” a different color. Keep the buttons visible and readable against both desktop and mobile hero backgrounds. On mobile, use one full-width first button and place the other two side-by-side only if they fit comfortably; otherwise stack them. Use the same capsule-button design language for other actions throughout the site.

HOMEPAGE
Create a complete homepage with:
- Hero headline: “Dünyanı xəritədən kəşf et”
- Brief Azerbaijani supporting text introducing GeoLab without unsupported claims
- The three hero buttons listed above
- A three-image geography carousel in the hero visual area:
  1. A realistic photographic or satellite-style view of the real Earth from space, with recognizable continents, oceans, and clouds; never use an abstract glowing green orb.
  2. A geographically accurate relief or map view of Azerbaijan and the Caucasus.
  3. A realistic nature landscape from Azerbaijan, such as mountains, forest, or Caspian coastline.
- Gentle image transitions, visible slide indicators, simple previous/next controls, and mobile swipe support. Keep the carousel from covering text or buttons and respect reduced-motion settings.
- Three clear destination cards for “Öyrən”, “Xəritələr”, and “Sınaqlar”
- Previews of learning topics, maps, and quizzes
- A short About GeoLab section with editable text
- A footer with the main navigation and the exact contact details below

LEARN PAGE — “ÖYRƏN”
Create a page for geography topics, explanations, and informational learning content. Use clear topic categories and article or lesson cards. Do not invent specific articles, facts, or dates; use clearly editable placeholders where content has not been provided.

MAPS PAGE — “XƏRİTƏLƏR”
Create a map gallery with clear category filters and map cards. Use accurate map imagery where available. Do not invent map titles, map features, or monetary prices. If a number is a map scale, format it as a scale such as “Miqyas: 1:1 500 000”, never as a currency amount. Use editable placeholders for map details that are not known.

QUIZZES PAGE — “SINAQLAR”
Create a geography quiz page with categories, a question card, answer options, a check-answer action, feedback states, and a next-question action. Do not show fabricated scores, rankings, user counts, or activity statistics. Do not preselect an answer on initial load. If using the question “Azərbaycanın ən hündür nöqtəsi hansıdır və hansı dağ silsiləsində yerləşir?”, the correct answer is “Bazardüzü dağı, Baş Qafqaz silsiləsi”. Do not invent other quiz facts; use editable placeholders unless verified source content is provided.

ABOUT PAGE — “HAQQIMIZDA”
Create a concise page explaining the purpose of GeoLab. Keep the text editable. Do not invent the founder’s biography, qualifications, organizational claims, achievements, user numbers, or project history.

CONTACT PAGE — “ƏLAQƏ”
Display these exact details and no invented alternatives:
Telefon: +994 70 556 46 49
E-poçt: qurbanovelmir084@gmail.com
Make the phone number a clickable tel link using tel:+994705564649 and the email a clickable mailto link using mailto:qurbanovelmir084@gmail.com. Include the same details in the footer.

RESPONSIVE, ACCESSIBILITY, AND FINAL REVIEW
Design every page for desktop and mobile. Use a readable layout, accessible color contrast, logical heading order, keyboard-visible focus states, and comfortable touch targets. Prevent clipping, overlap, tiny labels, and horizontal scrolling on mobile. Keep desktop layouts genuinely wide and mobile layouts easy to use on a phone.

Do not add fake content, ratings, statistics, prices, labels, or geographic claims. If information is missing or cannot be verified, use an editable placeholder and identify it as placeholder text. Before finishing, check that all 12 named screens exist and that the navigation, button labels, responsive layouts, and color system are consistent.
```

## Qeyd

Bu prompt vizual dizayn və prototip ekranları yaradır. Real məlumat bazası, işlək xəritə funksiyası, faktiki test nəticələrinin yoxlanması və canlı sayt funksionallığı ayrıca texniki icra tələb edir.
