# Almost Heaven Staffing
Next.js + Supabase starter. Upload the contents of this directory to a private GitHub repository, then import into Vercel (Next.js preset). No live data or secrets are included.

1. Create a new Supabase project. Run `supabase/schema.sql` in its SQL editor once.
2. In Vercel add NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY from Supabase project settings. Never use a service role key in the browser. Redeploy.
3. Create your clinician account through the website and confirm email. In SQL editor promote your own verified user: `update public.profiles set role='admin' where id='YOUR-AUTH-USER-UUID';` Facility accounts can similarly be promoted to `facility` by a trusted administrator. Set Supabase Auth site URL to your deployed domain.
4. Admin can publish jobs and create portal records using verified user UUIDs. Clinicians can submit timesheets; assign facility_id to a submitted timesheet in SQL editor before facility approval. Public forms write to the database; admins can view them. No actual jobs or accounts are seeded.
5. Test with separate admin, clinician, facility and anonymous accounts before launch. Add rate limiting/CAPTCHA to public forms, privacy notice, verified contact details and policies, backups and security review before accepting real applicants.

Local development: npm install; copy .env.example to .env.local and fill values; npm run dev. Build: npm run build.

Limitations: approved artwork is cropped for the hero and tiles; layout is adapted rather than pixel-identical. Hero includes embedded artwork text/buttons; actual buttons are below it. No document uploads, electronic signatures, payroll processing, payment processing, automated rewards or notifications are implemented. Portal records are manual, not integrated with third parties. Admin editing and facility assignment require SQL for existing records. This starter has not been deployed or integration-tested. Do not collect sensitive documents or financial information until security and compliance review is complete.
