---
layout: default
title: AI Projects
permalink: /project/
description: Explore CDR Dataset, RetractionSemantics, MPAGuard, Multi-Agent Dark-Web Safety and Room 1805 through interactive examples, research papers and code.
keywords: AI agents, nonmonotonic reasoning, alignment, MPAGuard, multi-principal authority resolution, RetractionSemantics, CDR Dataset, Room 1805
canonical_url: https://leobumjin.github.io/project/
serve_og_meta: true
---

<div class="project-page">
  <figure class="project-circuit">
    <canvas id="project-circuit-board" width="900" height="340" role="img" aria-label="An autonomous argumentation circuit. Evidence emerges throughout the network. Black and burgundy signals travel through the circuit. Each node lights up in the color of the most recent signal it receives."></canvas>
    <figcaption class="project-topics" role="group" aria-label="Filter projects by research topic" hidden>
      <button type="button" value="reasoning" data-tag="NMR" aria-pressed="false" aria-controls="project-list">
        <span class="topic-port" aria-hidden="true"></span>Nonmonotonic Reasoning
      </button>
      <button type="button" value="agent" aria-pressed="false" aria-controls="project-list">
        <span class="topic-port" aria-hidden="true"></span>AI Agent
      </button>
      <button type="button" value="alignment" aria-pressed="false" aria-controls="project-list">
        <span class="topic-port" aria-hidden="true"></span>AI Alignment
      </button>
    </figcaption>
  </figure>
  <div class="project-selection">
    <div role="status" aria-atomic="true"></div>
    <button type="button" aria-controls="project-list" hidden>Show all projects</button>
  </div>
  {% capture github_mark %}<img class="project-github" src="{{ '/assets/svg/github-mark.svg' | relative_url }}" width="24" height="24" alt="">{% endcapture %}
  <ul class="project-list" id="project-list" aria-label="AI projects">
    <li data-topics="reasoning">
      <div class="project-main">
        {% include figures/project-cdr.html %}
        <div class="project-heading">
          <h2 id="cdr-title"><a class="project-title-link" href="https://leobumjin.github.io/CDR-Dataset/">CDR <span>Dataset</span></a></h2>
        </div>
        <span class="project-credits">With {% include collaborators.html names="Jiyu Lim" join_last=true %}</span>
        <p>Explore 2,500 cases where context can change the answer.</p>
      </div>
      <div class="project-links">
        <a href="https://github.com/leobumjin/CDR-Dataset" aria-label="CDR Dataset on GitHub" title="View code on GitHub">{{ github_mark }}</a>
      </div>
    </li>
    <li data-topics="reasoning">
      <div class="project-main">
        <svg class="project-scene" viewBox="0 0 280 176" aria-hidden="true">
          <use href="{{ '/assets/svg/project-library.svg' | relative_url }}#east"/>
          <use class="project-notice" href="{{ '/assets/svg/project-library.svg' | relative_url }}#notice"/>
        </svg>
        <div class="project-heading">
          <h2 id="retraction-title"><a class="project-title-link" href="https://leobumjin.github.io/RetractionSemantics/">Retraction<wbr><span>Semantics</span></a></h2>
        </div>
        <span class="project-mobile-note">How much can one retraction change?</span>
        <p>Why can withdrawing the same evidence lead to opposite conclusions?</p>
      </div>
      <div class="project-links">
        <span class="project-venue">
          <img src="{{ '/assets/img/logos/iclr.svg' | relative_url }}" alt="ICLR" width="74" height="22">
          <time datetime="2027">2027</time>
        </span>
        <a href="https://github.com/leobumjin/RetractionSemantics" aria-label="RetractionSemantics on GitHub" title="View code on GitHub">{{ github_mark }}</a>
      </div>
    </li>
    <li data-topics="agent alignment" itemscope itemtype="https://schema.org/SoftwareSourceCode">
      <div class="project-main">
        {% include figures/project-authority.html %}
        <div class="project-heading">
          <h2 id="mpaguard-title" itemprop="name"><a class="project-title-link" itemprop="url" href="https://leobumjin.github.io/Multi-Principal-Authority-Resolution/"><span>MPAGuard</span></a></h2>
        </div>
        <span class="project-credits">With {% include collaborators.html names="Yonguk Park, Jongeun Baek, Yeonjea Kim, Jaesik Choi" join_last=true %}</span>
        <p itemprop="description">The agent checks whose rules apply, then follows the highest-priority person among them.</p>
      </div>
      <div class="project-links">
        <span class="project-venue">
          <img src="{{ '/assets/img/logos/iclr.svg' | relative_url }}" alt="ICLR" width="74" height="22">
          <time datetime="2027">2027</time>
        </span>
        <a data-label="OpenReview" itemprop="citation" href="https://openreview.net/forum?id=Y2R1fJKD5i" aria-label="MPAGuard paper on OpenReview" title="Multi-Principal Authority Resolution in Large Language Models">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 2h9l5 5v15H5ZM14 2v5h5M8 11h8M8 15h8M8 18h5"/></svg>
        </a>
        <a itemprop="codeRepository" href="https://github.com/leobumjin/Multi-Principal-Authority-Resolution" aria-label="MPAGuard on GitHub" title="View code on GitHub">{{ github_mark }}</a>
      </div>
    </li>
    <li data-topics="agent alignment">
      <div class="project-main">
        {% include figures/project-agents.html %}
        <div class="project-heading">
          <h2 id="safety-title"><a class="project-title-link" href="https://leobumjin.github.io/multiagent-darkweb-safety/"><span>Multi-Agent</span> <span>Dark-Web</span> <span>Safety</span></a></h2>
        </div>
        <span class="project-credits">With {% include collaborators.html names="Yonguk Park, Yeonjea Kim" join_last=true %}</span>
        <p>Trace a privacy breach through 100 simulated decisions by AI agents.</p>
      </div>
      <div class="project-links">
        <span class="project-venue">
          <img class="project-mbc-logo" src="{{ '/assets/img/organizations/mbc.png' | relative_url }}" alt="MBC" width="42" height="13">
          <time datetime="2027">2027</time>
        </span>
        <a data-label="YouTube" href="https://youtu.be/BdfQ0XvuVI8?t=118" aria-label="Multi-Agent Dark-Web Safety on YouTube" title="Watch the MBC segment on YouTube">
          <img src="{{ '/assets/svg/youtube.svg' | relative_url }}" width="30" height="30" alt="">
        </a>
        <a href="https://github.com/leobumjin/multiagent-darkweb-safety" aria-label="Multi-Agent Dark-Web Safety on GitHub" title="View code on GitHub">{{ github_mark }}</a>
      </div>
    </li>
    <li data-topics="alignment">
      <div class="project-main">
        <div class="project-scene project-room-thumbnail">
          <img class="project-team-photo" src="{{ site.img_path }}/room1805-team.webp" width="480" height="417" alt="The Room 1805 team around a table with laptops" loading="lazy">
          <img class="project-door" src="{{ site.img_path }}/room1805-logo.png" width="390" height="390" alt="" loading="lazy">
        </div>
        <div class="project-heading">
          <h2 id="room1805-title"><a class="project-title-link" href="{{ '/project/room1805/' | relative_url }}">Room <span>1805</span></a></h2>
        </div>
        <span class="project-credits">With {% include collaborators.html names="Yeonjea Kim, Jinsil Lee, Youngju Joung, Jaesik Choi" join_last=true %}</span>
        <p>Why do language models sometimes finish a sentence before refusing?</p>
      </div>
      <div class="project-links">
        <a class="project-venue project-acl" href="https://aclanthology.org/2026.findings-acl.1567/" title="Incomplete Prompt Jailbreaks in Large Language Models">
          <img src="{{ '/assets/img/logos/acl2026.png' | relative_url }}" width="120" height="23" alt="ACL 2026">
        </a>
        <a data-label="Team" href="{{ '/project/room1805/' | relative_url }}#team" aria-label="Room 1805 members" title="Meet the Room 1805 team">
          <img class="project-room-logo" src="{{ site.img_path }}/room1805-logo.png" width="36" height="36" alt="" loading="lazy">
        </a>
        <a href="https://github.com/room1805" aria-label="Room 1805 on GitHub" title="View Room 1805 on GitHub">{{ github_mark }}</a>
      </div>
    </li>
  </ul>
</div>

<script>
  (function () {
    var canvas = document.getElementById('project-circuit-board');
    var topics = document.querySelector('.project-topics');
    var buttons = topics.querySelectorAll('button');
    var projects = document.querySelectorAll('#project-list > li');
    var status = document.querySelector('.project-selection [role="status"]');
    var reset = document.querySelector('.project-selection button');
    var selectedTopic = null;
    var selectedAt = 0;
    var clock = 0;
    var reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    var context = canvas.getContext('2d');

    // Stagger the thumbnails when the project list is on screen.
    var projectList = document.getElementById('project-list');
    var sceneTimer;
    var listVisible = false;

    function syncScenes() {
      clearInterval(sceneTimer);
      projects.forEach(function (project) {
        project.classList.remove('scene-active');
      });
      if (!listVisible || document.hidden || reducedMotion.matches) return;

      var step = 0;
      var visible = Array.from(projects).filter(function (project) { return !project.hidden; });
      sceneTimer = setInterval(function () {
        visible.forEach(function (project, index) {
          project.classList.toggle('scene-active', (step + 8 - index) % 8 < 3);
        });
        step = (step + 1) % 8;
      }, 1000);
    }

    new IntersectionObserver(function (entries) {
      listVisible = entries[0].isIntersecting;
      syncScenes();
    }).observe(projectList);
    reducedMotion.addEventListener('change', syncScenes);
    document.addEventListener('visibilitychange', syncScenes);

    // Keep venue badges and single links visible. Group the remaining resources.
    var activeGroup;
    function closeResources() {
      if (!activeGroup) return;
      activeGroup.querySelector('button').setAttribute('aria-expanded', 'false');
      activeGroup.querySelector('.resource-card').hidden = true;
      activeGroup = null;
    }

    projects.forEach(function (project) {
      var links = project.querySelector('.project-links');
      var resources = links.querySelectorAll('a:not(.project-venue)');
      if (resources.length < 2) return;

      var group = document.createElement('div');
      group.className = 'resource-group';
      var trigger = document.createElement('button');
      var card = document.createElement('div');
      var title = project.querySelector('h2');
      card.className = 'resource-card';
      card.id = title.id + '-resources';
      card.hidden = true;
      trigger.type = 'button';
      trigger.setAttribute('aria-controls', card.id);
      trigger.setAttribute('aria-expanded', 'false');
      trigger.setAttribute('aria-label', title.textContent.trim() + ' links');

      resources.forEach(function (link, index) {
        if (index < 2) {
          var preview = link.firstElementChild.cloneNode(true);
          preview.setAttribute('aria-hidden', 'true');
          trigger.appendChild(preview);
        }
        link.append(link.dataset.label || (link.querySelector('.project-github') ? 'GitHub' : link.title));
        card.appendChild(link);
      });
      group.append(trigger, card);
      links.appendChild(group);

      function showResources() {
        closeResources();
        activeGroup = group;
        trigger.setAttribute('aria-expanded', 'true');
        card.hidden = false;
        var rect = trigger.getBoundingClientRect();
        group.classList.toggle('opens-below', rect.top < card.offsetHeight + 8 && rect.top < innerHeight - rect.bottom);
      }

      var hovering = false;
      group.addEventListener('pointerenter', function (event) {
        hovering = event.pointerType === 'mouse' && window.matchMedia('(any-hover: hover)').matches;
        if (hovering) showResources();
      });
      group.addEventListener('pointerleave', function (event) {
        if (hovering && activeGroup === group && !card.contains(document.activeElement)) closeResources();
        hovering = false;
      });
      trigger.addEventListener('click', function (event) {
        if (activeGroup !== group) showResources();
        else if (!event.detail || !hovering) closeResources();
      });
      group.addEventListener('focusout', function (event) {
        if (activeGroup === group && !group.contains(event.relatedTarget)) closeResources();
      });
    });

    document.addEventListener('pointerdown', function (event) {
      if (activeGroup && !activeGroup.contains(event.target)) closeResources();
    });
    document.addEventListener('keydown', function (event) {
      if (event.key !== 'Escape' || !activeGroup) return;
      if (activeGroup.contains(document.activeElement)) activeGroup.querySelector('button').focus();
      closeResources();
    });

    // Use the same topic assignments for the circuit and each project's tags.
    projects.forEach(function (project) {
      var tags = document.createElement('div');
      tags.className = 'project-topic-tags';
      buttons.forEach(function (button) {
        if (!project.dataset.topics.split(' ').includes(button.value)) return;
        var tag = document.createElement('button');
        tag.type = 'button';
        tag.value = button.value;
        tag.title = button.textContent.trim();
        tag.textContent = button.dataset.tag || tag.title;
        tag.setAttribute('aria-pressed', 'false');
        tag.setAttribute('aria-controls', 'project-list');
        tag.addEventListener('click', function () {
          selectTopic(selectedTopic === button ? null : button, true);
          tag.scrollIntoView({ block: 'nearest' });
        });
        tags.appendChild(tag);
      });
      if (tags.childElementCount) project.querySelector('.project-heading').appendChild(tags);
    });
    var tagButtons = document.querySelectorAll('.project-topic-tags button');

    function selectTopic(button, fromTag) {
      closeResources();
      selectedTopic = button;
      selectedAt = clock;
      buttons.forEach(function (topic) {
        topic.setAttribute('aria-pressed', String(topic === button));
      });

      tagButtons.forEach(function (tag) {
        tag.setAttribute('aria-pressed', String(!!button && tag.value === button.value));
      });

      var matches = [];
      projects.forEach(function (project) {
        var visible = !button || project.dataset.topics.split(' ').includes(button.value);
        project.hidden = !visible;
        if (visible) matches.push(project);
      });

      syncScenes();
      reset.hidden = !button;
      status.textContent = button
        ? button.textContent.trim() + ' · ' + matches.length + (matches.length === 1 ? ' project' : ' projects')
        : '';
      if (button && !fromTag && matches.length && matches[0].getBoundingClientRect().bottom > window.innerHeight) {
        matches[0].scrollIntoView({ block: 'nearest', behavior: reducedMotion.matches ? 'instant' : 'smooth' });
      }
      if (context) draw();
    }

    buttons.forEach(function (button) {
      button.addEventListener('click', function () {
        selectTopic(selectedTopic === button ? null : button);
      });
    });
    reset.addEventListener('click', function () {
      selectedTopic.focus({ preventScroll: true });
      selectTopic(null);
    });
    topics.hidden = false;

    if (!context) return;

    var view = { width: 900, height: 340 };
    var compact = window.matchMedia('(max-width: 640px)');
    var nodes = [];
    var edges = [];
    var states = [];
    var receipts = [];
    var evaluation = [];
    var accepted = 1;
    var undecided = 0;
    var rejected = -1;
    var lastFrame = 0;
    var nextTick = 0;
    var frameIndex = -1;
    var contextSettled = true;
    var seed = Date.now() >>> 0;
    var dark = { ink: '#ececee', idle: '#56565e', paper: '#0a0b10', red: '#c45770' };
    var light = { ink: '#171719', idle: '#c7c7cd', paper: '#ffffff', red: '#91304e' };
    var signalWait = 310;
    var signalTravel = 355;
    var arrivalWait = 75;
    var propagationStep = signalWait + signalTravel + arrivalWait;
    var contextHold = 680;
    var streams = [];
    var nextStream = 0;
    var preferRed = false;
    var streamTravel = 520;
    var streamRest = signalWait;

    function random() {
      seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0;
      return seed / 4294967296;
    }

    function shuffle(items) {
      var order = items.slice();
      for (var i = order.length - 1; i > 0; i -= 1) {
        var j = Math.floor(random() * (i + 1));
        var value = order[i];
        order[i] = order[j];
        order[j] = value;
      }
      return order;
    }

    function distance(a, b) {
      return Math.hypot(a.x - b.x, (a.y - b.y) * 1.35);
    }

    function nearest(node, candidates) {
      return candidates.filter(function (other) { return other !== node; }).sort(function (a, b) {
        return distance(node, a) - distance(node, b);
      });
    }

    function connect(source, target, relation) {
      target[relation].push(source.id);
      source.degree += 1;
      target.degree += 1;
      var edge = { from: source.id, to: target.id, exception: relation === 'attacks', lane: edges.length % 4, delivered: -Infinity };
      edges.push(edge);
      return edge;
    }

    for (var row = 0; row < 5; row += 1) {
      for (var column = 0; column < 9; column += 1) {
        if (random() < 0.13) continue;
        nodes.push({
          id: nodes.length,
          x: 47 + column * 100 + (random() - 0.5) * 51,
          y: 35 + row * 66 + (random() - 0.5) * 50,
          supports: [], attacks: [], degree: 0
        });
        states.push({ active: false, withdrawn: false, changed: -Infinity });
        receipts.push({ color: null, arrived: -Infinity });
      }
    }

    var order = shuffle(nodes);
    var evidenceNodes = order.slice(0, 7);
    var controlled = new Set(evidenceNodes.map(function (node) { return node.id; }));
    var ordinaryNodes = order.slice(evidenceNodes.length);

    ordinaryNodes.forEach(function (node, i) {
      if (i < 7) return;
      var sources = nearest(node, ordinaryNodes.slice(0, i));
      connect(sources[0], node, 'supports');
      if (sources[1] && distance(node, sources[1]) < 205 && random() < 0.62) {
        connect(sources[1], node, 'supports');
      }
    });

    var dependent = ordinaryNodes.slice(7);
    evidenceNodes.forEach(function (evidence) {
      nearest(evidence, dependent).slice(0, 3).forEach(function (target) {
        connect(evidence, target, 'attacks');
      });
    });
    shuffle(dependent).slice(0, 10).forEach(function (source) {
      var targets = nearest(source, dependent).filter(function (target) {
        return !target.supports.includes(source.id) && distance(source, target) < 230;
      });
      if (targets.length) connect(source, targets[Math.floor(random() * Math.min(3, targets.length))], 'attacks');
    });

    var contenders = ordinaryNodes.slice(0, 6);
    var availableEvidence = evidenceNodes.slice();
    var contests = [];
    while (contenders.length >= 2 && availableEvidence.length >= 2) {
      var left = contenders.shift();
      var right = nearest(left, contenders)[0];
      contenders.splice(contenders.indexOf(right), 1);

      // Separate the opposing routes so both signals can be seen at once.
      connect(left, right, 'attacks').lane = 0;
      connect(right, left, 'attacks').lane = 3;

      var againstLeft = nearest(left, availableEvidence)[0];
      availableEvidence.splice(availableEvidence.indexOf(againstLeft), 1);
      var againstRight = nearest(right, availableEvidence)[0];
      availableEvidence.splice(availableEvidence.indexOf(againstRight), 1);
      connect(againstLeft, left, 'attacks');
      connect(againstRight, right, 'attacks');
      contests.push([againstLeft.id, againstRight.id]);
    }

    var frames = [[]];

    function propagate(inputs) {
      var next = [];
      var changed = false;
      nodes.forEach(function (node) {
        var id = node.id;
        var verdict = undecided;
        var disabled = controlled.has(id) && !inputs.includes(id);
        var defeated = node.attacks.some(function (source) { return evaluation[source] === accepted; });
        var unsupported = node.supports.length && node.supports.every(function (source) { return evaluation[source] === rejected; });

        // Only grounded conclusions resolve. Mutually dependent attacks may stay undecided.
        if (disabled || defeated || unsupported) {
          verdict = rejected;
        } else {
          var hasSupport = !node.supports.length || node.supports.some(function (source) { return evaluation[source] === accepted; });
          var defended = node.attacks.every(function (source) { return evaluation[source] === rejected; });
          if (hasSupport && defended) verdict = accepted;
        }
        next[id] = verdict;
        if (verdict !== (evaluation[id] || undecided)) changed = true;
      });

      evaluation = next;
      nodes.forEach(function (node) {
        var id = node.id;
        var verdict = next[id];
        if (verdict === undecided && changed) return;
        var previous = states[id];
        var active = verdict === accepted;
        var withdrawn = !active && (previous.active || previous.withdrawn) && !controlled.has(id);
        if (active === previous.active && withdrawn === previous.withdrawn) return;
        states[id] = {
          active: active,
          withdrawn: withdrawn,
          previousActive: previous.active,
          previousWithdrawn: previous.withdrawn,
          changed: clock
        };
        if (active && !node.supports.length && !node.attacks.length) {
          receiveSignal(id, controlled.has(id) ? 'red' : 'ink');
        }
      });
      return changed;
    }

    function fieldHeight(x, y) {
      var time = reducedMotion.matches ? 0 : clock * 0.00085;
      return 12 * Math.sin(x * 0.018 + y * 0.020 - time)
        + 8 * Math.cos(y * 0.033 - x * 0.010 + time * 0.67);
    }

    // Anchor real junctions to the topic markers while the rest of the circuit moves.
    function pinTopics() {
      var bounds = canvas.getBoundingClientRect();
      if (!bounds.width || !bounds.height) return;
      nodes.forEach(function (node) { node.port = null; });
      buttons.forEach(function (button) {
        var marker = button.querySelector('.topic-port').getBoundingClientRect();
        var port = {
          button: button,
          x: (marker.left + marker.width / 2 - bounds.left) * 900 / bounds.width,
          y: (marker.top + marker.height / 2 - bounds.top) * view.height / bounds.height
        };
        var junction = nearest(port, nodes.filter(function (node) {
          return !node.port && node.degree >= 2;
        }))[0];
        if (junction) junction.port = port;
      });
    }

    function project(node) {
      if (node.port) return [node.port.x * view.width / 900, node.port.y];
      return [node.x * view.width / 900, node.y + fieldHeight(node.x, node.y) * 0.48];
    }

    function drawField(palette) {
      var events = reducedMotion.matches ? [] : nodes.filter(function (node) {
        return states[node.id].withdrawn && clock - states[node.id].changed < 1100;
      }).slice(0, 5);

      context.fillStyle = palette.ink;
      for (var row = 1; row < 19; row += 1) {
        for (var column = 1; column < 48; column += 1) {
          var u = column / 48;
          var v = row / 19;
          var x = 900 * u;
          var y = 18 + v * 300;
          var height = fieldHeight(x, y) * 1.55;
          events.forEach(function (event) {
            var age = (clock - states[event.id].changed) / 1000;
            var front = age * 160 - Math.hypot(x - event.x, y - event.y);
            if (front >= 0 && front < 64) height += 5 * Math.sin(front * 0.15) * (1 - front / 64) * (1 - age / 1.1);
          });
          var falloff = Math.pow(Math.sin(Math.PI * u) * Math.sin(Math.PI * v), 0.42);
          var crest = Math.max(0, Math.min(1, (height + 32) / 64));
          var size = 0.9 + crest * 1.35;
          context.globalAlpha = falloff * (0.12 + crest * 0.4);
          context.fillRect(u * view.width - size / 2, y + height - size / 2, size, size);
        }
      }
      context.globalAlpha = 1;
    }

    function linePoints(edge) {
      var start = project(nodes[edge.from]);
      var end = project(nodes[edge.to]);
      var dx = Math.abs(start[0] - end[0]);
      var dy = Math.abs(start[1] - end[1]);
      var offset = (edge.lane - 1.5) * (compact.matches ? 5 : 7);
      if (dx > dy * 0.85) {
        var cornerX = (start[0] + end[0]) / 2 + offset;
        return [start, [cornerX, start[1]], [cornerX, end[1]], end];
      }
      var cornerY = (start[1] + end[1]) / 2 + offset;
      return [start, [start[0], cornerY], [end[0], cornerY], end];
    }

    function drawSignal(points, fraction, tail, dotSize) {
      var lengths = points.slice(1).map(function (point, i) {
        return Math.abs(point[0] - points[i][0]) + Math.abs(point[1] - points[i][1]);
      });
      var totalLength = lengths.reduce(function (total, length) { return total + length; }, 0);
      var reach = fraction * totalLength;
      var segmentStart = 0;
      var nextDot = 3 + 4.5 * Math.max(0, Math.ceil(((tail || 0) * totalLength - 3) / 4.5));
      var size = dotSize || 1.8;

      lengths.forEach(function (length, i) {
        if (!length || segmentStart >= reach) return;
        var end = Math.min(segmentStart + length, reach);
        while (nextDot <= end) {
          var part = (nextDot - segmentStart) / length;
          var x = points[i][0] + (points[i + 1][0] - points[i][0]) * part;
          var y = points[i][1] + (points[i + 1][1] - points[i][1]) * part;
          context.fillRect(x - size / 2, y - size / 2, size, size);
          nextDot += 4.5;
        }
        segmentStart += length;
      });
    }

    function signalColor(edge, active, withdrawn) {
      if (edge.exception) return active ? 'red' : null;
      if (withdrawn) return 'red';
      return active ? 'ink' : null;
    }

    function settledSignal(edge) {
      var source = states[edge.from];
      if (clock - source.changed < signalWait + signalTravel) return null;
      return signalColor(edge, source.active, source.withdrawn);
    }

    function receiveSignal(id, color) {
      receipts[id] = { color: color, arrived: clock };
    }

    function transitionColor(edge, source) {
      return signalColor(edge, source.active, source.withdrawn) || 'ink';
    }

    function updateDeliveries() {
      var delay = reducedMotion.matches ? 0 : signalWait + signalTravel;
      edges.forEach(function (edge) {
        var source = states[edge.from];
        if (source.changed === edge.delivered || clock - source.changed < delay) return;
        edge.delivered = source.changed;
        receiveSignal(edge.to, transitionColor(edge, source));
      });
    }

    function updateStreams() {
      if (reducedMotion.matches) {
        streams = [];
        return;
      }

      streams = streams.filter(function (stream) {
        var age = clock - stream.started;
        if (age >= streamTravel && !stream.arrived) {
          receiveSignal(stream.edge.to, stream.color);
          stream.arrived = true;
        }
        if (age < streamTravel + streamRest) return true;
        var outgoing = edges.filter(function (edge) {
          return edge.from === stream.edge.to && !stream.visited.has(edge.to);
        });
        if (!outgoing.length || stream.visited.size >= 5) return false;
        var unseen = outgoing.filter(function (edge) { return !receipts[edge.to].color; });
        var routes = unseen.length ? unseen : outgoing;
        stream.edge = routes[Math.floor(random() * routes.length)];
        stream.color = settledSignal(stream.edge) || (stream.edge.exception ? 'red' : stream.color);
        stream.visited.add(stream.edge.to);
        stream.started = clock;
        stream.arrived = false;
        return true;
      });

      if (clock < nextStream || streams.length >= 4) return;
      var free = edges.filter(function (edge) {
        return (settledSignal(edge) || receipts[edge.from].color) &&
          !streams.some(function (stream) { return stream.edge === edge; });
      });
      var unseen = free.filter(function (edge) { return !receipts[edge.to].color; });
      var pool = unseen.length ? unseen : free;
      var preferredColor = preferRed ? 'red' : 'ink';
      var preferred = pool.filter(function (edge) { return settledSignal(edge) === preferredColor; });
      var candidates = preferred.length ? preferred : pool;
      if (!candidates.length) return;
      var edge = candidates[Math.floor(random() * candidates.length)];
      var color = settledSignal(edge) || (edge.exception ? 'red' : receipts[edge.from].color);
      streams.push({ edge: edge, color: color, visited: new Set([edge.from, edge.to]), started: clock, arrived: false });
      preferRed = !preferRed;
      nextStream = clock + 570;
    }

    function draw() {
      var palette = document.documentElement.dataset.theme === 'dark' ? dark : light;
      context.clearRect(0, 0, view.width, view.height);
      drawField(palette);
      edges.forEach(function (edge) {
        var source = states[edge.from];
        var age = clock - source.changed;
        var progress = reducedMotion.matches ? 1 : Math.max(0, Math.min(1, (age - signalWait) / signalTravel));
        var previous = signalColor(edge, source.previousActive, source.previousWithdrawn);
        var current = signalColor(edge, source.active, source.withdrawn);
        var points = linePoints(edge);

        context.beginPath();
        context.moveTo(points[0][0], points[0][1]);
        points.slice(1).forEach(function (point) { context.lineTo(point[0], point[1]); });
        context.strokeStyle = palette.idle;
        context.lineWidth = 0.72;
        context.globalAlpha = 0.5;
        context.setLineDash(edge.exception ? [3, 3.5] : [2, 2]);
        context.stroke();
        context.setLineDash([]);

        if (previous && progress < 1) {
          context.fillStyle = palette[previous];
          context.globalAlpha = previous === 'red' ? 0.76 : 0.46;
          drawSignal(points, 1, progress);
        }
        if (progress > 0 && progress < 1) {
          var movingColor = transitionColor(edge, source);
          context.fillStyle = palette[movingColor];
          context.globalAlpha = movingColor === 'red' ? 0.76 : 0.65;
          drawSignal(points, progress);
        } else if (current && progress === 1) {
          context.fillStyle = palette[current];
          context.globalAlpha = current === 'red' ? 0.76 : 0.46;
          drawSignal(points, 1);
        }
        var start = nodes[edge.from].port;
        var end = nodes[edge.to].port;
        var reverse = end && end.button === selectedTopic;
        if (reverse || (start && start.button === selectedTopic)) {
          var reach = reducedMotion.matches ? 1 : Math.min(1, (clock - selectedAt) / 240);
          context.fillStyle = palette.red;
          context.globalAlpha = 0.95;
          drawSignal(reverse ? points.reverse() : points, reach, 0, 2.4);
        }
        context.globalAlpha = 1;
      });

      streams.forEach(function (stream) {
        var progress = (clock - stream.started) / streamTravel;
        if (progress >= 1) return;
        context.fillStyle = palette[stream.color];
        context.globalAlpha = 0.85;
        drawSignal(linePoints(stream.edge), progress, Math.max(0, progress - 0.23), 2.65);
      });
      context.globalAlpha = 1;

      nodes.forEach(function (node) {
        var receipt = receipts[node.id];
        var position = project(node);
        var x = position[0];
        var y = position[1];
        var color = receipt.color ? palette[receipt.color] : palette.idle;
        var size = compact.matches ? 8 : 9;
        context.fillStyle = palette.paper;
        context.fillRect(x - size / 2, y - size / 2, size, size);
        context.strokeStyle = color;
        context.lineWidth = 1;
        context.globalAlpha = receipt.color === 'red' ? 1 : receipt.color ? 0.78 : 0.56;
        context.strokeRect(x - size / 2, y - size / 2, size, size);
        if (receipt.color) {
          var age = clock - receipt.arrived;
          var charge = !reducedMotion.matches ? Math.max(0, 1 - age / signalWait) : 0;
          var core = 3 + charge * 1.8;
          context.fillStyle = color;
          context.fillRect(x - core / 2, y - core / 2, core, core);
        }
        context.globalAlpha = 1;
      });
    }

    function resize() {
      view.width = compact.matches ? 580 : 900;
      var pixelRatio = Math.min(2, window.devicePixelRatio || 1);
      canvas.width = Math.round(view.width * pixelRatio);
      canvas.height = Math.round(view.height * pixelRatio);
      context.setTransform(pixelRatio, 0, 0, pixelRatio, 0, 0);
      pinTopics();
      draw();
    }

    function nextContext() {
      frameIndex = (frameIndex + 1) % frames.length;
      if (frameIndex === 0) {
        var matchups = shuffle(contests).map(function (sides) { return shuffle(sides); });
        var baseline = matchups.map(function (sides) { return sides[0]; });
        frames = [baseline];
        matchups.forEach(function (sides, index) {
          var previous = frames[frames.length - 1];
          var next = previous.slice();
          next[index] = sides[1];
          frames.push(next);
        });
        if (availableEvidence.length) frames[frames.length - 1].push(availableEvidence[0].id);
      }
      evaluation = [];
    }

    function animate(now) {
      clock += Math.min(64, now - (lastFrame || now)) * 0.45;
      lastFrame = now;
      if (clock >= nextTick) {
        if (contextSettled) nextContext();
        contextSettled = !propagate(frames[frameIndex]);
        nextTick = clock + (contextSettled ? contextHold : propagationStep);
        updateDeliveries();
        updateStreams();
        draw();
      } else if (!reducedMotion.matches) {
        updateDeliveries();
        updateStreams();
        draw();
      }
      window.requestAnimationFrame(animate);
    }

    compact.addEventListener('change', resize);
    resize();
    window.requestAnimationFrame(animate);
  })();
</script>
