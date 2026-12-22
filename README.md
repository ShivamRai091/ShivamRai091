# Hi, I'm Shivam Rai 👋

**QA Tester Intern | B.Sc. Computer Science (2027) | Web Development & AI Projects**

Mumbai Metropolitan Region, India · [LinkedIn](https://www.linkedin.com/in/shivam-ajay-rai-10239726) · [Portfolio](https://shivamrai091.github.io/sd8-portfolio/)

## About Me

I am a Computer Science undergraduate and QA Tester Intern at Versatyle. My project work includes database-driven web applications, cloud-based web development and multilingual chatbots. I am interested in improving software quality and building practical technology solutions.

**Open to:** QA and software testing internships, junior development roles, AI training, AI response evaluation and coding evaluation, including remote opportunities.

## Experience

### QA Tester Intern — Versatyle
*Remote · December 2026 – Present*

- Internship focus: manual and automated testing, API testing and backend verification.
- Assigned areas include Python/Flask, SQL database testing, debugging and Git/GitHub collaboration.

## Selected Projects

### Blood Donor Finder
[Project website](https://blood-donor-finder-fc4n.onrender.com/)

A database-driven web application for donor discovery and blood request management.
- Donor registration, search and blood request workflows
- Administrator dashboard and analytics
- PHP backend, PostgreSQL database and Docker configuration

**Technologies:** PHP · PostgreSQL · HTML · CSS · Docker  
**Source:** Private repository

### Smiley Samvad 8.8 V2
[Project website](https://smiley-samvad-h1jhbj.freebuff.site/)

A multilingual chatbot prototype supporting Hindi, English and Hinglish.
- Browser-based chat with conversational context
- Optional local AI and Ollama integration
- Browser-supported voice input and playback
- Python and JavaScript regression test files

**Technologies:** Python · JavaScript · HTML · CSS

### Rai Real Estate MVP
[Project website](https://rai-real-estate-v2.raish-real-estate.workers.dev/)

A property-listing and construction-services web application MVP.
- Property browsing, search filters and enquiry forms
- Owner dashboard and construction portfolio management
- Construction cost estimator

**Technologies:** JavaScript · HTML · CSS · Cloudflare Workers · D1 SQL · Wrangler

## Coding & Programming Showcase

Selected short excerpts from my project source files. These illustrate implementation and testing patterns without exposing complete application code or private data.

<details>
<summary><b>JavaScript — Input validation | Rai Real Estate MVP</b></summary>

```javascript
function asInteger(value,min,max,label){
 const n=Number(value);
 if(!Number.isSafeInteger(n)||n<min||n>max)throw new RangeError(`${label} must be between ${min} and ${max}`);
 return n;
}
```

Validates numeric inputs and rejects values outside an allowed range.

</details>

<details>
<summary><b>PHP — Data validation | Blood Donor Finder</b></summary>

```php
$group = $input['blood_group'] ?? null;
if (!is_string($group) || !in_array($group, BDF_PROFILE_GROUPS, true)) {
    $errors[] = 'Select a valid blood group.';
} else {
    $data['blood_group'] = $group;
}
```

Validates a submitted value against an allowed list before database operations.

</details>

<details>
<summary><b>PostgreSQL — Aggregation | Blood Donor Finder</b></summary>

```sql
SELECT blood_group,
    COUNT(*) AS request_count,
    COALESCE(SUM(units_required),0) AS units_required
FROM blood_requests
WHERE status IN ('pending','approved')
GROUP BY blood_group
```

Groups open requests and calculates aggregate demand without displaying individual donor or requester records.

</details>

<details>
<summary><b>Python — Automated HTTP regression test | Smiley Samvad V2</b></summary>

```python
def test_javascript_mime_type(self):
    status, headers, body = self.request("GET", "/brain.mjs")
    self.assertEqual(status, 200)
    self.assertIn("text/javascript", dict(headers)["Content-Type"])
    self.assertIn(b"export function reply", body)
```

Checks response status, content type and expected JavaScript output using Python unittest.

</details>

*These are source excerpts, not standalone applications. Full source, credentials and private records are not included here.*



## Technical Skills

| Area | Technologies & focus |
| --- | --- |
| Programming | Python, JavaScript, PHP, SQL |
| Frontend | HTML, CSS |
| Databases | PostgreSQL, Cloudflare D1; familiarity with MongoDB |
| Cloud & tools | Cloudflare Workers, Docker, Git, GitHub |
| QA | Manual testing, API testing, automation fundamentals |
| AI & data | Chatbot development, machine learning fundamentals, Microsoft Excel |

## Education

**Bachelor of Science in Computer Science** — Expected 2027  
Bhavna Trust Junior and Degree College of Commerce & Science, University of Mumbai

## Let's Connect

I am interested in opportunities to contribute, learn from experienced teams and develop reliable software.

[Connect on LinkedIn](https://www.linkedin.com/in/shivam-ajay-rai-10239726) · [Explore my portfolio](https://shivamrai091.github.io/sd8-portfolio/)

---

*Project descriptions reflect reviewed source files. Supplied website links have not been independently tested for current availability.*
