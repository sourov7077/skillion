📘 SKILLION SRS — MODULE 04

Trust Score & Reputation System (Complete)

---

1. Trust Score System

1.1 Trust Score Overview

What is Trust Score?

· A numerical representation of a user's trustworthiness on the platform
· Ranges from 0 to 100
· Calculated using multiple weighted factors
· Dynamic and updates in real-time
· Visible to all users (with privacy controls)
· Used for search ranking, recommendations, and feature access

Trust Score Philosophy

· Trust Before Profit
· Transparency in calculation
· Users can improve their score
· Score reflects real-world trust
· Encourages positive behavior
· Discourages fraudulent activities
· Builds a safer platform community

Trust Score Display

· Numerical value (0-100)
· Percentage representation
· Color-coded indicator:
  · Red (0-40): Low Trust
  · Yellow (41-70): Medium Trust
  · Green (71-100): High Trust
· Trust badge on profile
· Score breakdown available
· Score history graph

---

1.2 Trust Score Factors

1.2.1 Identity Verification (25% Weight)

Email Verification (5 points)

· ✅ Verified email address
· ✅ Email confirmed via OTP
· ✅ Email not temporary/disposable
· ✅ Email not associated with spam
· ❌ Unverified: 0 points

Phone Verification (5 points)

· ✅ Verified phone number
· ✅ Phone confirmed via OTP
· ✅ Phone not virtual/Google Voice
· ❌ Unverified: 0 points

Identity Verification (10 points)

· ✅ Government ID uploaded
· ✅ ID verified via third-party API
· ✅ Photo matches ID
· ✅ Selfie verification completed
· ✅ ID not expired
· ✅ ID not on fraud list
· ❌ Unverified: 0 points

Address Verification (5 points)

· ✅ Physical address provided
· ✅ Utility bill uploaded
· ✅ Address verified
· ✅ Not a PO box (unless valid)
· ❌ Unverified: 0 points

---

1.2.2 Professional Verification (20% Weight)

Professional Email Verification (5 points)

· ✅ Company email domain
· ✅ Email verified via OTP
· ✅ Domain not temporary
· ❌ Unverified: 0 points

Employment Verification (5 points)

· ✅ Work experience verified
· ✅ Company email confirmation
· ✅ Offer letter uploaded
· ✅ Manager recommendation
· ❌ Unverified: 0 points

Education Verification (5 points)

· ✅ Degree/Certificate uploaded
· ✅ Institution verification
· ✅ Transcript verification
· ✅ Third-party API verification
· ❌ Unverified: 0 points

Skill Verification (5 points)

· ✅ Skill test passed (MCQ)
· ✅ Practical assignment completed
· ✅ Admin/Expert review passed
· ✅ Peer endorsement (10+)
· ❌ Unverified: 0 points

---

1.2.3 Activity & Engagement (20% Weight)

Account Age (5 points)

· 0-1 month: 1 point
· 1-6 months: 2 points
· 6-12 months: 3 points
· 1-2 years: 4 points
· 2+ years: 5 points

Login Frequency (5 points)

· Logged in today: +1
· Logged in this week: +1
· Logged in this month: +1
· Consistent activity: +2
· Inactive for 30 days: -1 point

Content Creation (5 points)

· Articles posted: 1 point per 5 articles (max 3)
· Projects shared: 1 point per 3 projects (max 2)
· Blog posts: 1 point per 3 posts (max 2)
· Portfolio items: 1 point per 5 items (max 2)
· Regular content publishing: +1

Community Engagement (5 points)

· Comments made: 1 point per 20 comments (max 2)
· Likes given: 1 point per 100 likes (max 1)
· Helpful responses: +1 point
· Collaborative projects: +1 point
· Positive interactions: +1 point

---

1.2.4 Reputation & Feedback (20% Weight)

Average Rating (10 points)

· 5.0 stars: 10 points
· 4.5-4.9: 8 points
· 4.0-4.4: 6 points
· 3.5-3.9: 4 points
· 3.0-3.4: 2 points
· Below 3.0: 0 points

Number of Reviews (5 points)

· 0-5 reviews: 0 points
· 6-10 reviews: 1 point
· 11-20 reviews: 2 points
· 21-50 reviews: 3 points
· 51-100 reviews: 4 points
· 100+ reviews: 5 points

Endorsement Count (5 points)

· 0-10 endorsements: 1 point
· 11-50 endorsements: 2 points
· 51-100 endorsements: 3 points
· 101-500 endorsements: 4 points
· 500+ endorsements: 5 points

---

1.2.5 Transaction History (15% Weight)

Freelancing History (5 points)

· 0 jobs completed: 0 points
· 1-5 jobs: 1 point
· 6-20 jobs: 2 points
· 21-50 jobs: 3 points
· 51-100 jobs: 4 points
· 100+ jobs: 5 points

Sales History (5 points)

· 0 sales: 0 points
· 1-10 sales: 1 point
· 11-50 sales: 2 points
· 51-100 sales: 3 points
· 101-500 sales: 4 points
· 500+ sales: 5 points

Dispute Resolution (5 points)

· No disputes: 5 points
· 1 dispute (resolved amicably): 3 points
· 1 dispute (resolved by admin): 1 point
· 2+ disputes: 0 points
· Fraud/malicious behavior: -10 points

---

1.3 Trust Score Calculation

Formula

```
Trust Score = (Identity Score × 0.25) +
              (Professional Score × 0.20) +
              (Activity Score × 0.20) +
              (Reputation Score × 0.20) +
              (Transaction Score × 0.15)

Where each factor score is 0-100
```

Real-time Updates

· Score updates after every significant action
· Trigger events:
  · Login
  · Profile update
  · Verification completed
  · Review received
  · Job completed
  · Sale made
  · Dispute resolved

Score Decay

· Inactivity for 30 days: -1 point per month
· Inactivity for 90 days: -2 points per month
· Inactivity for 180 days: -5 points per month
· Inactivity for 365+ days: -10 points per month

Recalculation Schedule

· After each verified action: Immediate
· Daily: Automated recalculation
· Weekly: Full system review
· Monthly: Score summary sent to user

---

1.4 Trust Score Tiers

Tier Score Range Badge Benefits
Trust Defender 0-20 🛡️ Basic access only, Limited features
Trust Builder 21-40 ⚡ Standard features, Basic visibility
Trust Partner 41-60 🤝 Increased visibility, Higher trust in search
Trusted Professional 61-80 ⭐ Featured in search, Priority support
Trust Elite 81-100 👑 Maximum benefits, Premium features unlocked

---

2. Reputation System

2.1 Reputation Overview

What is Reputation?

· User's standing within the community
· Based on quality, contribution, and professionalism
· Affects visibility, trust, and opportunities
· Builds over time through positive actions
· Can be damaged through negative behavior
· Reflected in badges, rankings, and privileges

Reputation vs Trust Score

· Reputation: Social standing within community
· Trust Score: Objective measure of reliability
· Both complement each other
· Both influence user experience
· Both are visible to other users

---

2.2 Reputation Factors

2.2.1 Content Quality (25% Weight)

Article Quality

· Views per article
· Average read time
· Shares count
· Comments received
· Positive reactions
· Feature selection (editor's pick)

Project Quality

· Stars from community
· Forks/uses (if code)
· Views and engagement
· Client satisfaction (if freelance)

Blog Quality

· Readership
· Engagement rate
· Shares and bookmarks

Portfolio Quality

· Portfolio views
· Project likes
· Client testimonials
· Awards received

---

2.2.2 Community Contribution (25% Weight)

Helpful Responses

· Q&A answers accepted as best
· Upvotes received
· Downvotes received (penalty)
· Helpful comments on posts

Tutorials & Guides

· Tutorials published
· Positive feedback
· Shares and saves

Mentorship

· Mentoring sessions conducted
· Mentee satisfaction
· Mentee success stories

Community Moderation

· Reporting violations (positive)
· Flagging spam (positive)
· Abuse reported (positive)

Knowledge Sharing

· Wiki articles created
· Documentation contributions
· Translation contributions

---

2.2.3 Professional Achievements (20% Weight)

Certifications

· Certificates earned
· Course completions
· Skill test passed
· Professional verification

Job Performance

· On-time delivery rate
· Quality of work rating
· Repeat clients
· Client recommendations

Sales Performance

· Products sold
· Customer satisfaction
· Positive reviews
· Top seller ranking

Awards & Recognition

· Platform awards
· Community awards
· "Top Contributor" status
· "Expert" badge

---

2.2.4 Peer Recognition (30% Weight)

Endorsements

· Number of endorsements
· Quality of endorsers (their reputation)
· Skill endorsements
· Professional endorsements

Recommendations

· Written recommendations
· Video testimonials
· LinkedIn-style recommendations

Reviews

· Positive reviews
· Detailed reviews
· Reviews from high-reputation users

Collaborations

· Successful collaborations
· Partner recommendations
· Team project contributions

Thank You Messages

· Public thank you notes
· Client appreciation
· Peer appreciation

---

2.3 Reputation Score Calculation

Formula

```
Reputation Score = (Content Quality × 0.25) +
                   (Community Contribution × 0.25) +
                   (Professional Achievements × 0.20) +
                   (Peer Recognition × 0.30)
```

Score Range

· Minimum: 0
· Maximum: 5000
· Displayed as points + level

Reputation Levels

Level Points Required Badge Privileges
Newcomer 0-49 🌱 Basic features, Limited visibility
Active Member 50-199 🌿 Standard features, Can endorse others
Community Member 200-499 🌳 Higher visibility, Can create groups
Trusted Member 500-999 🌟 Featured content, Priority support
Top Contributor 1000-2499 🏅 Expert badge, Beta features access
Community Leader 2500-4999 👑 Elite status, Admin connections
Legend 5000+ 🌟✨ Legend badge, Advisory opportunities

---

3. Rating & Review System

3.1 Rating System

Rating Types

· ⭐ Overall Rating (1-5 stars)
· ⭐ Quality Rating (1-5 stars)
· ⭐ Communication Rating (1-5 stars)
· ⭐ Delivery Rating (1-5 stars)
· ⭐ Professionalism Rating (1-5 stars)
· ⭐ Value Rating (1-5 stars)

Rating Contexts

· Freelancer performance
· Seller product quality
· Content quality
· Service delivery
· Collaboration experience
· Mentorship quality
· Course quality
· Event organization

Rating Rules

· One rating per transaction
· Must wait 7 days to rate (cooling period)
· Cannot rate yourself
· Cannot rate without interaction
· Ratings can be edited within 24 hours
· Ratings can be removed if abusive
· Rating history visible

---

3.2 Review System

Review Types

· Text review (minimum 10 characters)
· Video review (optional)
· Audio review (optional)
· Detailed review with sections
· Pros and Cons section
· Would you recommend? (Yes/No)

Review Sections

· Summary
· Strengths
· Areas for improvement
· Would work with again?
· Recommend to others?
· Rating breakdown

Review Features

· Reply to reviews
· Like reviews
· Flag inappropriate reviews
· Report fake reviews
· Review analytics
· Average review score

---

3.3 Review Moderation

Automatic Moderation

· Spam detection
· Profanity filter
· Offensive content detection
· Fake review detection
· Duplicate review detection

Manual Moderation

· Admin review of flagged reviews
· Review appeal process
· Review removal for violation
· Review editing (admin only)

Review Guidelines

· Be honest and constructive
· No offensive language
· No personal attacks
· No fake reviews
· No promotion/spam
· No irrelevant content

---

3.4 Review Analytics

For Users

· Average rating (all categories)
· Rating distribution
· Recent reviews
· Review response rate
· Review sentiment analysis
· Improvement suggestions

For Admin

· Review trends
· Fake review detection
· Review quality score
· Platform-wide rating average
· Review removal rate

---

4. Endorsement System

4.1 Endorsement Types

Skill Endorsements

· Endorse a specific skill
· Validate expertise level
· Context: How you know the user
· Comment on skill strength

Professional Endorsements

· Endorse work quality
· Endorse reliability
· Endorse communication
· Endorse problem-solving

Soft Skill Endorsements

· Leadership
· Teamwork
· Creativity
· Adaptability
· Time management

Overall Endorsement

· General recommendation
· Short testimonial
· Would work with again

---

4.2 Endorsement Rules

Who Can Endorse?

· Must have interacted with the user
· Must have been on platform for 30+ days
· Must have minimum reputation level 3
· Cannot endorse themselves
· One endorsement per skill per user

Endorsement Limit

· Maximum 10 endorsements per day
· Maximum 100 endorsements per user total
· Maximum 50 per skill

Endorsement Weight

· From high-reputation user: 2x weight
· From verified user: 1.5x weight
· From long-time user: 1.25x weight

---

4.3 Endorsement Management

Endorsement Request

· Request endorsement from someone
· Auto-request after collaboration
· Personalized message

Endorsement Acceptance

· Accept endorsement
· Thank endorser
· Show on profile

Endorsement Removal

· User can hide endorsements
· User can remove endorsements
· Admin can remove fake endorsements

---

5. Recommendation System

5.1 Recommendation Types

Professional Recommendations

· For work quality
· For skills
· For collaboration
· For leadership

Personal Recommendations

· Character
· Reliability
· Integrity
· Communication

---

5.2 Recommendation Features

Recommendation Request

· Send request to collaborator
· Personalized message
· Auto-reminder

Recommendation Writing

· Title (50 characters)
· Content (500 characters)
· Relationship type
· Duration of collaboration

Recommendation Display

· Show on profile
· Show in portfolio
· Show in job applications

---

6. Trust & Safety

6.1 Fraud Detection

Types of Fraud

· Fake accounts
· Bot accounts
· Spam content
· Scams
· Phishing attempts
· Payment fraud
· Identity theft
· Review fraud

Detection Methods

· AI/ML algorithms
· Behavior analysis
· Pattern recognition
· Anomaly detection
· Manual reporting
· Third-party verification

Red Flags

· Multiple accounts from same IP
· Suspicious login patterns
· Unusual transaction patterns
· Fake ratings/reviews
· Inconsistent profile information

---

6.2 Trust & Safety Dashboard

For Users

· Trust score overview
· Reputation overview
· Privacy settings
· Security alerts
· Recent activity
· Trust tips

For Admins

· Trust score overview (all users)
· Suspicious accounts list
· Fraud detection alerts
· Trust score distribution
· Trust score analytics
· Safety recommendations

---

✅ Module 04 Summary

Category Count
Trust Score Factors 20+
Reputation Factors 15+
Rating Types 6
Review Features 15+
Endorsement Types 4
Recommendation Types 2
Fraud Detection Methods 8+

---

🔜 COMING UP NEXT

📘 SKILLION SRS — MODULE 05

Verification System

What We'll Cover:

· Email Verification
· Phone Verification
· Identity Verification (KYC)
· Professional Verification
· Education Verification
· Skill Verification
· Company Verification
· Organization Verification
· Document Verification
· Live Verification
· AI-based Verification
· Verification Badges
· Verification Workflow
· Verification Challenges

---

আমি প্রস্তুত। পরবর্তী মডিউল চাইলে বলুন! 🚀