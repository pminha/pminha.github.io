---
layout: about
title: about
permalink: /

profile:
  align: left
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  position: Integrated M.S. / Ph.D. student
  affiliation: '<a href="https://chem.kaist.ac.kr/eng" target="_blank" rel="noopener noreferrer">Department of Chemistry, KAIST</a>'
  lab: '<a href="https://wooyoun.kaist.ac.kr/" target="_blank" rel="noopener noreferrer">Intelliget Chemistry Lab</a> · <a href="https://scholar.google.com/citations?user=elJ5KrcAAAAJ&hl=en" target="_blank" rel="noopener noreferrer">Prof. Woo Youn Kim</a>'
  more_info:

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  .post > .post-header {
    display: none;
  }

  .about-profile-heading {
    margin-bottom: 1.35rem;
  }

  .about-profile-heading h1 {
    margin-bottom: 0.75rem;
    font-size: 2.35rem;
    line-height: 1.15;
    font-weight: 700;
  }

  .about-profile-heading .role,
  .about-profile-heading .affiliation,
  .about-profile-heading .lab {
    margin: 0.12rem 0;
    color: var(--global-text-color);
    font-size: 1.02rem;
    line-height: 1.45;
  }

  @media (max-width: 575px) {
    .about-profile-heading h1 {
      font-size: 2rem;
    }
  }

  .about-socials {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 1.2rem;
    margin-bottom: 2.25rem;
  }

  .about-socials .social-link {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    color: var(--global-theme-color);
    font-size: 0.95rem;
    text-decoration: none;
  }

  .about-socials .social-link:hover {
    color: var(--global-hover-color);
    text-decoration: underline;
  }

</style>

<div class="about-profile-heading">
  <h1>
  {{ site.first_name }}{% if site.middle_name %} {{ site.middle_name }}{% endif %}
  {{ site.last_name }}
  </h1>
  {% if page.profile.position %}
    <p class="role">{{ page.profile.position }}</p>
  {% endif %}
  {% if page.profile.affiliation %}
    <p class="affiliation">{{ page.profile.affiliation }}</p>
  {% endif %}
  {% if page.profile.lab %}
    <p class="lab">{{ page.profile.lab }}</p>
  {% endif %}
</div>

Hi there! I'm Minha Park, currently undergoing an integrated Master's / Ph.D. program in the Department of Chemistry in KAIST, supervised by Prof. Woo Youn Kim. I'm focusing on computational/__AI-based biochemistry__ and am currently interested in molecular representations, co-folding models, and AI-driven molecular generation!

I plan to use this website to log my research updates, publications, and (hopefully) ongoing projects and notes. Please feel free to reach out to me through any of my socials if you have any questions!

<nav class="about-socials" aria-label="Profile links">
  <a class="social-link" href="mailto:pminha@kaist.ac.kr">
    <i class="fa-solid fa-envelope"></i><span>Email</span>
  </a>
  <!--TODO update these fields asap <a class="social-link" href="https://scholar.google.com/citations?user=YOUR_ID" target="_blank" rel="noopener noreferrer">
    <i class="ai ai-google-scholar"></i><span>Scholar</span>
  </a>
  <a class="social-link" href="https://orcid.org/YOUR-ORCID" target="_blank" rel="noopener noreferrer">
    <i class="ai ai-orcid"></i><span>ORCID</span>
  </a> -->
  <a class="social-link" href="https://github.com/pminha" target="_blank" rel="noopener noreferrer">
    <i class="fa-brands fa-github"></i><span>GitHub</span>
  </a>
  <a class="social-link" href="https://www.linkedin.com/in/pminha" target="_blank" rel="noopener noreferrer">
    <i class="fa-brands fa-linkedin"></i><span>LinkedIn</span>
  </a>
</nav>
