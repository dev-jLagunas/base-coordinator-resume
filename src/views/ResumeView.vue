<script setup>
import ResumeHeader from '@/components/ResumeHeader.vue'
import WorkExperience from '@/components/reusable/WorkExperience.vue'
import ContactComponent from '@/components/reusable/ContactComponent.vue'
import SkillsComponent from '@/components/reusable/SkillsComponent.vue'
import AchievementsComponent from '@/components/reusable/AchievementsComponent.vue'
import EducationComponent from '@/components/reusable/EducationComponent.vue'
import LanguagesComponent from '@/components/reusable/LanguagesComponent.vue'
import CertificationsComponent from '@/components/reusable/CertificationsComponent.vue'
import PassionsComponent from '@/components/reusable/PassionsComponent.vue'
</script>

<template>
  <main class="main-content-container resume-wrapper">
    <section class="left-grid-container">
      <ResumeHeader />
      <div class="ux-section">
        <h3 class="section-title ux-title">UX EXPERIENCE</h3>
        <WorkExperience
          id="ux-capstone"
          url="https://dev-jlagunas.github.io/bean-and-beast/#/"
          jobTitle="UX Designer (Capstone Project)"
          employerName="Bean & Beast"
          jobDate="07/2025"
          employerLocation="Personal Project"
          :jobDescriptions="[
            {
              bold: 'Followed the complete UX design thinking process: ',
              detail:
                'Conducted user interviews, synthesized insights, created empathy maps, personas, journey maps, Crazy 8s, wireframes, and hi-fi prototypes to build a fully realized brand and product experience from scratch.',
            },
            {
              bold: 'Designed a fictional chocolate brand with cohesive storytelling: ',
              detail:
                'Crafted six character-driven animal personas and matched them with striking abstract visuals and emotionally resonant packaging to create a memorable premium chocolate gifting experience.',
            },
            {
              bold: 'Coded a fully responsive e-commerce site using Vue and Tailwind CSS: ',
              detail:
                'Engineered a reusable component structure, global Pinia store, and dynamic cart modal to streamline development and ensure scalability across products, merchandise, and user flows.',
            },
            {
              bold: 'Applied UX best practices to every design and code decision: ',
              detail:
                'Used Figma for prototyping, prioritized clarity and consistency, and built reusability into both UI patterns and code logic to simulate a real professional workflow.',
            },
          ]"
        />

        <WorkExperience
          id="ux-cafe"
          jobTitle="UX Designer"
          url="https://cafe-triangle.com/"
          employerName="Cafe Triangle"
          jobDate="07/2022 to 05/2023"
          employerLocation="Ishikawa, Japan"
          :jobDescriptions="[
            {
              bold: 'Conducted real-world UX research: ',
              detail:
                'Analyzed 15+ cafe websites and visited 10 local cafes to study space flow, touchpoints, and digital insights that shaped the siteʼs structure and tone.',
            },
            {
              bold: 'Designed and coded a multilingual, fully responsive site: ',
              detail:
                'Built an Angular site with Tailwind CSS featuring three language options, mobile-first layouts, tap-to-call actions, and a structured, filterable menu.',
            },
            {
              bold: 'Transformed business values into digital UX: ',
              detail:
                'Turned the cafe’s cross-cultural atmosphere into a clear, welcoming interface with vibrant visuals, intuitive navigation, and cohesive branding.',
            },
          ]"
        />
        <WorkExperience
          jobTitle="UX Designer"
          jobDate="02/2025 to 07/2025"
          employerName="University of San Diego"
          employerLocation="San Diego, CA"
          :jobDescriptions="[
            {
              bold: 'Rebuilt project system for campus events: ',
              detail:
                'Designed a Notion-based workflow with timelines, ownership, and documentation to eliminate confusion and improve cross-team coordination.',
            },
            {
              bold: 'Created reusable design system for marketing: ',
              detail:
                'Produced 50+ brand-aligned assets and a campaign structure that unified print, email, and digital content into a meaningful student experience.',
            },
            {
              bold: 'Redesigned weekly newsletter with UX focus: ',
              detail:
                'Applied analytics and feedback to improve hierarchy and clarity to launch a cleaner, more action-driven version set to release in Fall 2025.',
            },
          ]"
        />
      </div>
      <h3 class="section-title">WORK EXPERIENCE</h3>
      <WorkExperience
        jobTitle="Career Events and Marketing Coordinator"
        jobDate="02/2025 to 07/2025"
        employerName="University of San Diego"
        employerLocation="San Diego, CA"
        :jobDescriptions="[
          {
            bold: 'Coordinated logistics for major events: ',
            detail:
              'Managed in-person and virtual career fairs, networking events, and panels, including vendors, registration, space, and on-site setup.',
          },
          {
            bold: 'Led year-round marketing operations: ',
            detail:
              'Planned campaigns, ran social media, and maintained brand consistency across flyers, newsletters, and digital content.',
          },
          {
            bold: 'Guided student marketing team: ',
            detail:
              'Worked with 3 interns to create content, edit videos, and support high-volume events and workflows.',
          },
        ]"
      />
      <WorkExperience
        id="work-cafe"
        jobTitle="Owner/Manager"
        jobDate="06/2021 to 04/2024"
        employerName="Cafe Triangle"
        employerLocation="Ishikawa, Japan"
        :jobDescriptions="[
          {
            bold: 'Built and launched full business plan: ',
            detail:
              'Wrote a detailed plan covering market research, financials, and operations, guiding the successful launch and daily management of Cafe Triangle.',
          },
          {
            bold: 'Improved operational efficiency and sustainability: ',
            detail:
              'Cut monthly expenses by 7% through waste reduction strategies and halved plastic use by switching to paper-based packaging.',
          },
          {
            bold: 'Boosted brand visibility and engagement: ',
            detail:
              'Led brand content and events that increased foot traffic by 12% and grew monthly sales by 10%, driven by original food photography, local press coverage, and community collaborations.',
          },
        ]"
      />

      <WorkExperience
        jobTitle="Assistant Language Teacher"
        jobDate="09/2019 to 03/2021"
        employerName="Board of Education"
        employerLocation="Ishikawa, Japan"
        :jobDescriptions="[
          {
            bold: 'Facilitated English language learning: ',
            detail:
              'Helped plan and deliver engaging lessons that improved average test scores by 15% and increased participation among 100+ students across age and proficiency levels.',
          },
          {
            bold: 'Promoted cross-cultural exchange: ',
            detail:
              'Led activities and events that reached over 300 students, fostering a culturally inclusive environment and boosting community engagement and retention.',
          },
        ]"
      />
      <WorkExperience
        jobTitle="English Instructor"
        jobDate="07/2015 to 12/2018"
        employerName="Aeon Corporation"
        employerLocation="Ishikawa, Japan"
        :jobDescriptions="[
          {
            bold: 'Advanced English language skills: ',
            detail:
              'Delivered personalized instruction using AEON curriculum, helping 4 students pass TOEFL/TOEIC exams and qualify for study abroad, while consistently improving test scores across age groups.',
          },
          {
            bold: 'Supported school campaign success: ',
            detail:
              'Assisted in planning and executing monthly promotions, contributing to a 36-month streak of meeting financial targets.',
          },
          {
            bold: 'Led quarterly teacher workshops: ',
            detail:
              'Facilitated development sessions on student-centered teaching, followed by check-ins with instructors to assess classroom improvements.',
          },
        ]"
      />
      <WorkExperience
        jobTitle="VIP Concierge"
        jobDate="10/2006 to 01/2013"
        employerName="Viejas Casino and Resort"
        employerLocation="Alpine, CA"
        :jobDescriptions="[
          {
            bold: 'Built and maintained customer relationships: ',
            detail: `Kept strong interpersonal relationships with guests while providing exceptional service in a fun and professional manner.`,
          },
          {
            bold: 'Maintained strict confidentiality: ',
            detail: `Protected guest information and upheld all casino policies related to privacy and compliance.`,
          },
          {
            bold: 'Stayed informed on promotions and events: ',
            detail: `Regularly updated my knowledge of current casino offerings to assist guests accurately, enhance their experience, and ensure consistent communication across the team.`,
          },
        ]"
      />
    </section>
    <section class="right-grid-container">
      <h3 class="section-title">CONTACT</h3>
      <ContactComponent />
      <h3 class="section-title">SKILLS</h3>
      <SkillsComponent />
      <h3 class="section-title">CERTIFICATIONS</h3>
      <CertificationsComponent />
      <h3 class="section-title">ACHIEVEMENTS</h3>
      <AchievementsComponent />
      <h3 class="section-title">EDUCATION</h3>
      <EducationComponent />
      <h3 class="section-title">LANGUAGES</h3>
      <LanguagesComponent />
      <h3 class="section-title">PASSIONS</h3>
      <PassionsComponent />
    </section>
  </main>
</template>

<style scoped>
.main-content-container {
  display: grid;
  grid-template-columns: 2fr 0.5fr;
  gap: 1rem;
  position: relative;
}

.ux-section {
  background-color: rgb(243, 239, 239);
  padding: 1rem;
  margin-top: 0.5rem;
  margin-right: 0.5rem;
}

.basic-title {
  margin-top: 1rem;
  font-size: var(--size-medium);
}

.section-title {
  font-size: var(--size-medium);
  border: 2px solid var(--primary-color);
  margin-block: 1rem;
  width: fit-content;
  padding: 5px 10px;
}

.left-grid-container {
  border-right: 2px solid black;
}

.right-grid-container {
  font-size: var(--size-reg);
}
</style>
