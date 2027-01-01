# Maa Dental Clinic — Master Prompt Build: Research & QA
Date: 1 Jan 2027. Public sources only; clinic NOT contacted; main site untouched.

## Verified facts used (fresh re-verification 1 Jan 2027)
- Maa Dental Clinic, Juhu Nagar, Sector 9, Vashi, Navi Mumbai, Maharashtra 400703.
  Source: HealthFinder listing of Google data — https://healthfinder.in/hospital/maa-dental-clinic-navi-mumbai/
- Phone +91 98193 27552 (user-supplied number matches HealthFinder/Google listing exactly).
  Used for tel: and wa.me/919819327552 links.
- Hours Mon–Sat 10:00 AM–9:00 PM, Sunday closed (Google listing via HealthFinder).
- Google rating 4.7 from 73 reviews, as reported October 2026 (HealthFinder). Shown attributed + dated; no review schema.
- Coordinates 19.079439, 72.997957 (prior Places audit) used only in schema.

## Conflicting (not published as fact)
- Justdial "Dr. Ma Dental & Polyclinic", Block F-2 & A-1, 1st Floor, Near Sector 9,
  Opposite Motimala Jewellery, Mon–Sun 9 AM–9 PM, 6 doctors, 109 ratings (4.2).
  https://www.justdial.com/Mumbai/Dr-Ma-Dental-Polyclinic-Near-Sector-9-Opposite-Motimala-Jewellery-Vashi/022P122396_BZDET/reviews
  Sunday hours conflict with Google listing → site says Sunday closed per Google, "please confirm".
- Doctor name appearing in reviews is NOT published: no official verification of identity,
  qualifications or registration. Doctors section is a clearly labelled placeholder panel.

## Treatments published (only those mentioned in public patient reviews)
Teeth cleaning & scaling (Google review, Suresh Lavangare), metallic tooth/crown fitting
(same review), dental implants (Justdial reviews, Elias Dcosta Sep 2025 + others),
root canal treatment (Justdial reviews), dental fillings incl. cosmetic filling
(Justdial reviews), children's dentistry + braces (Justdial reviews).
Site states clinic confirms suitability/options/price; no prices published.
Other same-name clinics in Valsad/Ankleshwar/Odisha found in search were excluded as different businesses.

## Testimonials
Short attributed excerpts only: Suresh Lavangare (Google), Justdial reviewer (children),
Elias Dcosta (Justdial, Sep 2025). Doctor names inside quotes elided.

## Imagery
No authentic clinic photographs publicly available with usable licence.
All images are AI-generated concept/illustrative visuals, labelled on-page
("Concept image — not the clinic" / "Illustrative image"). Hero 3D is an abstract
translucent enamel-inspired sculpture (Three.js), not a tooth model.

## Owner confirmation still needed
Exact clinic name (Maa vs Dr. Ma), doctor profile + qualifications + registration,
confirmed treatment list + prices, real clinic/team photographs, exact shop/floor,
Sunday & holiday hours, whether WhatsApp accepts appointment enquiries, email/social, domain.

## QA
- Local serve HTTP 200 for index + 4 images; DOM dump confirms 6 treatment cards,
  form options, testimonials, doctor placeholder, WhatsApp links render.
- Desktop + phone hero screenshots iterated (loader, logo wrap, mobile type scale, 3D placement).
- Roman Hindi scan: 0 hits. Medical-claim scan: no pain-free/sterilisation/experience claims.
- EN default + हिन्दी Devanagari selector translates headings, buttons, treatments, form.
- Reduced-motion respected; WebGL failure leaves hero fully usable; sticky mobile Call/WhatsApp.
