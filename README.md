# StayEase — Student Accommodation Booking Website

StayEase is a web-based platform that helps students moving to a new city
find safe, verified, and affordably-priced PG/hostel accommodation. Students
can search, filter, and compare properties by city, budget, and gender
preference, view full property details, and shortlist ("Interested")
properties for later — all without page reloads.

Built as an **Internshala Full Stack Web Development with AI** internship
project by **Anjali Singh** (BCA, Semester IV).

---

## ✨ Features

- **User Registration & Login** — secure accounts with hashed passwords
- **Search & Filters** — filter by city, max budget, and gender, updated live via AJAX
- **Property Details** — dedicated page per property with photos, amenities, description, and rating
- **Shortlist ("Interested")** — one-click button built as a **React component**, with no page reload
- **Responsive Design** — works cleanly on mobile, tablet, and desktop (Bootstrap 5)
- **Offline Demo Fallback** — falls back to a static `data.json` file if no PHP/MySQL backend is available

## 🛠️ Tech Stack

| Layer      | Technology                                              |
|------------|----------------------------------------------------------|
| Frontend   | HTML5, CSS3, Bootstrap 5, JavaScript (Fetch API / AJAX)  |
| Component  | React (compiled with esbuild into a standalone bundle)   |
| Backend    | PHP (PDO)                                                 |
| Database   | MySQL                                                     |

## 📁 Folder Structure

```
StudentAccommodationWebsite/
├── sql/
│   └── schema.sql              # Database schema + sample data
├── backend-php/
│   ├── config/
│   │   ├── db.php              # MySQL connection (PDO)
│   │   └── headers.php         # Common JSON/CORS headers
│   └── api/
│       ├── properties.php      # GET  - list + filter properties
│       ├── property_detail.php # GET  - single property + amenities
│       ├── signup.php          # POST - register a user
│       ├── login.php           # POST - authenticate a user
│       └── interest.php        # POST - toggle shortlist (AJAX)
├── frontend/
│   ├── index.html              # Property Listing Page
│   ├── property-detail.html    # Property Detail Page
│   ├── login.html               # Login Page
│   ├── register.html            # Register Page
│   ├── css/style.css
│   ├── js/
│   │   ├── main.js              # AJAX logic + rendering
│   │   └── data.json            # Offline/demo sample data
│   └── react/
│       ├── src/ShortlistApp.jsx # React component source
│       └── dist/bundle.js       # Compiled, dependency-free bundle
├── screenshots/                 # Deliverable screenshots
├── LICENSE
└── README.md
```

## 🚀 Running the Project Locally

1. Import `sql/schema.sql` into MySQL (creates the `student_accommodation` database with sample data).
2. Update `backend-php/config/db.php` with your MySQL username/password.
3. Serve the `backend-php/` and `frontend/` folders through a PHP-enabled web server (e.g. XAMPP/WAMP, or `php -S localhost:8000`).
4. Open `frontend/index.html` through that server in a browser.

> **Note:** If opened without a PHP server (e.g. directly as a file), the site automatically falls back to the bundled `js/data.json` sample data, so the listing and detail pages still work for demo purposes.

### Rebuilding the React bundle (optional)

If you edit `frontend/react/src/ShortlistApp.jsx`, recompile it with [esbuild](https://esbuild.github.io/):

```bash
npm install react react-dom esbuild --save-dev
npx esbuild frontend/react/src/ShortlistApp.jsx --bundle --minify \
  --outfile=frontend/react/dist/bundle.js --loader:.jsx=jsx
```

## ✅ Testing

The following features were manually tested before submission:

| Feature                | Test Performed                        | Status  |
|-------------------------|-----------------------------------------|---------|
| Login                   | Valid and invalid credentials            | ✅ Pass |
| Registration             | New signup + duplicate email check       | ✅ Pass |
| Search & Filter          | City, budget, and gender combinations    | ✅ Pass |
| AJAX (Filtering)         | Grid updates with no page reload         | ✅ Pass |
| AJAX (Interested)        | Mark/unmark toggles instantly            | ✅ Pass |
| React Component          | ShortlistButton renders on listing & detail pages | ✅ Pass |
| Responsive Layout        | Mobile, tablet, and desktop breakpoints  | ✅ Pass |
| Offline Demo Fallback    | data.json loads when the API is unavailable | ✅ Pass |

## 🔭 Future Scope

- AI-based recommendations based on past searches and shortlists
- Online booking system with owner confirmation workflow
- Map integration showing commute distance from college
- Payment gateway for deposits/rent
- Admin dashboard for property owners

## 📄 Internshala Submission Checklist

- [x] User registration & login (hashed passwords)
- [x] Property search & filtering via AJAX
- [x] Property detail page
- [x] Shortlist feature as a React component
- [x] Responsive Bootstrap design
- [x] Normalized MySQL schema (5 tables)
- [x] README with setup instructions
- [ ] Add live screenshots for Login, Register, and Mobile view to `screenshots/`
- [ ] Fill in GitHub repo URL and Live Demo URL in the project document

## 📚 References

- [PHP Documentation](https://www.php.net/docs.php)
- [React Documentation](https://react.dev/)
- [Bootstrap Documentation](https://getbootstrap.com/docs/5.3/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [MDN Web Docs — Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

## 📝 License

This project is licensed under the [MIT License](LICENSE).
