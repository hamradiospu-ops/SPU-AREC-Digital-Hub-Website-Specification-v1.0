# SPU AREC Digital Hub — Website Specification v1.0

## 1. Project Identity
- Product: SPU AREC Digital Hub
- Organization: ชมรมวิทยุสมัครเล่นและการสื่อสารอิเล็กทรอนิกส์ มหาวิทยาลัยศรีปทุม
- Academic year baseline: 2569
- Primary objective: public website + learning hub + radio information hub + project archive + admin CMS

## 2. Source Baseline
This specification uses the club documents supplied in the project conversation as the initial source of truth. Where the documents do not specify a value, the website uses an editable placeholder or leaves the field blank rather than inventing institutional data.

Source-derived items include the club objectives/direction, advisor names, initial committee roles, and the frequency information. The supplied emergency plan identifies RCC as a central communication hub and describes command/communication architecture. The policy document describes Active Learning, SDR/RF learning, APRS, Emergency Communication Network, research, and academic-service directions.

## 3. Public Information Architecture
1. `/` Home
2. `/about` About Club
3. `/members` Public Member Directory (only records marked public)
4. `/news` News
5. `/announcements` Announcements
6. `/events` Activities
7. `/workshops` Workshops
8. `/calendar` Calendar
9. `/learning` Learning Center
10. `/radio` Radio Hub
11. `/projects` Projects & Research
12. `/documents` Public Documents
13. `/gallery` Gallery
14. `/emergency` Emergency Communication
15. `/uploads/<filename>` controlled file delivery

## 4. Home Page
- Club identity and logo
- Introductory description
- Quick-access cards
- Latest news
- Upcoming activities
- Direction statement: Learn / Practice / Research / Communicate

## 5. About / Organization
Editable content:
- Club description
- Objectives
- Direction
- Advisors
- Committee by academic year
- Member directory visibility

## 6. Content Management
Admin can create, edit, delete and publish/draft the following:
- News
- Announcements
- Events
- Workshops
- Advisors
- Committee
- Members
- Projects
- Documents
- Radio Services links
- Frequencies
- Gallery
- Website settings

## 7. Event / Workshop Model
Event fields:
- title
- date
- start/end time
- location
- description
- registration URL
- cover image
- status

Workshop fields additionally support:
- category
- instructor

## 8. Learning Center
Initial categories:
- Radio Basic
- Radio Operation
- Digital Communication
- Emergency Communication

The production CMS can be extended with database-backed learning articles in the next iteration.

## 9. Radio Hub
Admin-managed entities:
- frequencies
- radio service links
- repeaters can be added as a future table/module
- net schedule can be added as a future module

Important: the supplied frequency document states that some communication/frequency information is internal and should not be disclosed externally. Therefore the implementation includes `access_level` on frequency/document records and does not expose member/admin records publicly by default.

## 10. Emergency Communication
Public page is intentionally high-level. Operationally sensitive details should be restricted to approved users/documents. The supplied plan describes RCC as the central communication hub and identifies the club's role in technical support, assistant net control, training, signal surveys and legal/licensing coordination.

## 11. Admin CMS
URL: `/admin`

### Roles
- superadmin
- admin (schema-ready; can be expanded)
- staff (schema-ready; can be expanded)
- member (schema-ready; can be expanded)

### Admin modules
- Dashboard
- Content
- People
- Radio / Knowledge
- System settings
- Activity logs
- Password change

## 12. Database
SQLite tables:
- users
- settings
- advisors
- committee
- members
- news
- announcements
- events
- workshops
- projects
- documents
- radio_links
- frequencies
- gallery
- activity_logs

SQLite is appropriate for the initial small-to-medium deployment. For a substantially concurrent production deployment, migrate to PostgreSQL.

## 13. Security Baseline
- Password hashes via Werkzeug
- Signed Flask sessions
- Jinja HTML escaping
- Admin-only decorators
- Upload extension allowlist
- Upload size limit
- Access level fields for sensitive records
- Activity logging

Production requirements:
- HTTPS
- strong `SPU_AREC_SECRET`
- production WSGI server
- reverse proxy
- regular database/file backup
- CSRF protection should be added before public production deployment
- rate limiting / login lockout should be added before public production deployment

## 14. Deployment
Local:
1. `python -m venv .venv`
2. activate environment
3. `pip install -r requirements.txt`
4. `python app.py`
5. open `http://127.0.0.1:5000`

Docker:
- `docker build -t spu-arec .`
- `docker run -p 5000:5000 -e SPU_AREC_SECRET='replace-with-long-random-secret' spu-arec`

## 15. Initial Admin Account
- username: `admin`
- password: `admin123!`

Change this immediately after first login.

## 16. Future Modules
- database-backed Learning Center editor
- repeater directory
- Net Control calendar
- member login/profile
- QR member card
- workshop registration database
- certificate management
- PDF/Excel export
- 2FA
- PostgreSQL migration
- richer emergency restricted area
- integration with APRS/Telegram/IoT services
