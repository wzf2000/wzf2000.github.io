---
layout: page
permalink: /repositories/
title: repositories
description: My GitHub repositories.
nav: true
nav_order: 3
---

{% if site.data.repositories.github_users %}

## GitHub users

<div class="repositories d-flex flex-wrap flex-md-row flex-column align-items-stretch">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## Research & Academic

<div class="repositories d-flex flex-wrap flex-md-row flex-column align-items-stretch">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}

{% if site.data.repositories.github_engineering_repos %}

---

## Engineering & Open Source

<div class="repositories d-flex flex-wrap flex-md-row flex-column align-items-stretch">
  {% for repo in site.data.repositories.github_engineering_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}

<script>
  (function () {
    const TTL = 30 * 60 * 1000;
    function fetchCached(key, url) {
      try {
        const raw = sessionStorage.getItem(key);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Date.now() - parsed.ts < TTL) return Promise.resolve(parsed.data);
        }
      } catch (e) {}
      return fetch(url)
        .then(function (res) {
          if (!res.ok) throw new Error(res.status);
          return res.json();
        })
        .then(function (data) {
          try {
            sessionStorage.setItem(key, JSON.stringify({ ts: Date.now(), data: data }));
          } catch (e) {}
          return data;
        });
    }

    document.querySelectorAll("[data-github-user]").forEach(function (card) {
      const user = card.getAttribute("data-github-user");
      fetchCached("gh_user_" + user, "https://api.github.com/users/" + user)
        .then(function (data) {
          const reposEl = card.querySelector(".js-gh-repos");
          const followersEl = card.querySelector(".js-gh-followers");
          if (reposEl && typeof data.public_repos === "number") reposEl.textContent = data.public_repos;
          if (followersEl && typeof data.followers === "number") followersEl.textContent = data.followers;
        })
        .catch(function () {});
    });

    document.querySelectorAll("[data-github-repo]").forEach(function (card) {
      const repo = card.getAttribute("data-github-repo");
      fetchCached("gh_repo_" + repo, "https://api.github.com/repos/" + repo)
        .then(function (data) {
          const descEl = card.querySelector(".js-gh-desc");
          const starsEl = card.querySelector(".js-gh-stars");
          const forksEl = card.querySelector(".js-gh-forks");
          const langEl = card.querySelector(".js-gh-lang");
          if (descEl && data.description) descEl.textContent = data.description;
          if (starsEl && typeof data.stargazers_count === "number") starsEl.textContent = data.stargazers_count;
          if (forksEl && typeof data.forks_count === "number") forksEl.textContent = data.forks_count;
          if (langEl && data.language) langEl.textContent = data.language;
        })
        .catch(function () {});
    });
  })();
</script>
