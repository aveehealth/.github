<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aveehealth/.github/main/profile/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aveehealth/.github/main/profile/assets/banner-light.svg">
  <img alt="Avee Health" src="https://raw.githubusercontent.com/aveehealth/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

### Smile again with quality healthcare

**Virtual primary care for British Columbia — from home, without the waiting room.**

[![Website](https://img.shields.io/badge/avee.health-1AB9E9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://avee.health)
[![Careers](https://img.shields.io/badge/We_are_hiring-002139?style=for-the-badge&logo=github&logoColor=white)](https://avee.health/careers)
[![British Columbia](https://img.shields.io/badge/British_Columbia-Canada-1AB9E9?style=for-the-badge)](https://avee.health)

<br>

<img alt="Avee's panda mascot sitting in front of the Avee clinic in Burnaby, BC" src="https://raw.githubusercontent.com/aveehealth/.github/main/profile/assets/panda-storefront.jpg" width="520">

</div>

---

## What we're building

Getting a family doctor in British Columbia can mean a waitlist. Getting a prescription refilled
can mean a day off work. **Avee Health** is a telemedicine platform that closes that gap: patients
book online and talk to a BC-licensed physician — for prescriptions, doctor's notes, lab
requisitions, specialist referrals, and everyday medical care.

Our mission is a future where healthcare is **easy for patients, rewarding for providers, and
sustainable for the system.** That means we don't build for the patient alone — we build for
everyone in the visit.

|  | What they get |
|---|---|
| 🧑‍💻 **Patients** | Book online, talk to a physician, and get prescriptions, notes, lab requisitions, and referrals — from anywhere in BC. |
| 🩺 **Doctors** | A practice panel with integrated voice, charting, and scheduling, so clinicians spend their time on care instead of paperwork. |
| 💊 **Pharmacies** | Prescriptions delivered straight to the dispensary, plus the ability to book appointments on a patient's behalf. |
| 🗂️ **Clinic staff** | Tooling for the medical office assistants who keep scheduling, intake, and follow-up moving. |

## What that looks like in engineering

Healthcare is an unusually rich problem space — a lot of the interesting work isn't the CRUD, it's
the seams between systems that were never designed to talk to each other.

- **Booking & scheduling** — real availability across many providers, held to real-world clinic rules.
- **A doctor panel with voice built in** — appointments and telephony in one surface, not two.
- **Ambient scribing** — turning a recorded visit into a structured clinical note the physician can sign.
- **Lab result ingestion** — normalizing lab feeds and routing results to the right chart and clinician.
- **Fax, in 2026** — Canadian healthcare still runs on fax; so we built a pipeline that treats it as a first-class channel.
- **EMR integration** — meeting clinics inside the EMR they already use, rather than asking them to leave it.

## How it's built

| Layer | What we use |
|---|---|
| **Backend** | Python · Django · Celery · PHP |
| **Frontend** | TypeScript · Vue 3 · Next.js · Tailwind CSS |
| **Data** | MariaDB · Redis · Meilisearch |
| **Infrastructure** | AWS (Canadian regions) · Terraform · Ansible · Docker · ECS |
| **AI** | LLM-assisted scribing, call handling, and support workflows |

Patient data is health information under BC and Canadian privacy law, so it stays in Canadian
regions and correctness and uptime are treated as product requirements — not afterthoughts.

## Working with us

We're a small team with a lot of surface area, which means real ownership: you'll ship things that
patients and physicians touch the same week. If building software that measurably shortens the
distance between a person and their doctor sounds like your kind of problem —

**[See open roles →](https://avee.health/careers)**

## A note on this organization

Most of our repositories are **private**. We handle patient health information, so that's
deliberate — this page is the public face of the org rather than an index of our code.

<div align="center">

---

[Website](https://avee.health) · [For Doctors](https://avee.health/doctors) · [For Pharmacies](https://avee.health/pharmacy) · [Careers](https://avee.health/careers) · [Contact](https://avee.health/contact-us)

<sub>Made with care in British Columbia, Canada 🇨🇦</sub>

</div>
