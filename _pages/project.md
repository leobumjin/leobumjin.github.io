---
layout: default
title: AI Projects
permalink: /project/
---

<div class="project-page">
  <figure class="project-circuit">
    <canvas id="project-circuit-board" width="900" height="340" role="img" aria-label="An autonomous argumentation circuit. Evidence emerges throughout the network. Solid lines carry support, dashed lines carry attacks, and withdrawals propagate in burgundy."></canvas>
  </figure>
  <div class="project-table-shell">
    <table class="project-table" aria-label="AI projects">
      <thead>
        <tr><th scope="col">Project</th><th scope="col">Description</th><th scope="col">Links</th></tr>
      </thead>
      <tbody>
        <tr>
          <td>
            <div class="project-table-entry">
              <span class="project-pixel-icon project-pixel-icon--cdr" aria-hidden="true"></span>
              <h2 class="project-card-title"><a href="https://leobumjin.github.io/CDR-Dataset/">CDR Dataset</a></h2>
            </div>
          </td>
          <td><p class="project-description">Test how changing context overturns defaults.</p></td>
          <td>
            <div class="project-card-actions">
              <a href="https://leobumjin.github.io/CDR-Dataset/">Dataset</a>
              <a href="https://github.com/leobumjin/CDR-Dataset">GitHub</a>
            </div>
          </td>
        </tr>
        <tr>
          <td>
            <div class="project-table-entry">
              <span class="project-pixel-icon project-pixel-icon--symret" aria-hidden="true"></span>
              <h2 class="project-card-title"><a href="https://leobumjin.github.io/SymRet-Dataset/">SymRet Dataset</a></h2>
            </div>
          </td>
          <td><p class="project-description">Trace how belief retraction propagates through rules.</p></td>
          <td>
            <div class="project-card-actions">
              <a href="https://leobumjin.github.io/SymRet-Dataset/">Dataset</a>
              <a href="https://github.com/leobumjin/SymRet-Dataset">GitHub</a>
            </div>
          </td>
        </tr>
        <tr>
          <td>
            <div class="project-table-entry">
              <span class="project-pixel-icon project-pixel-icon--safety" aria-hidden="true"></span>
              <h2 class="project-card-title"><a href="https://leobumjin.github.io/multiagent-darkweb-safety/">Multi-Agent Dark-Web Safety</a></h2>
            </div>
          </td>
          <td><p class="project-description">Study privacy violations in multi-agent systems.</p></td>
          <td>
            <div class="project-card-actions">
              <a href="https://leobumjin.github.io/multiagent-darkweb-safety/">Site</a>
              <a href="https://youtu.be/BdfQ0XvuVI8?t=118">YouTube</a>
              <a href="https://github.com/leobumjin/multiagent-darkweb-safety">GitHub</a>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<script>
  (function () {
    var canvas = document.getElementById('project-circuit-board');
    var context = canvas.getContext('2d');
    if (!context) return;

    var view = { width: 900, height: 340 };
    var compact = window.matchMedia('(max-width: 640px)');
    var reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    var nodes = [];
    var edges = [];
    var states = [];
    var evaluation = [];
    var accepted = 1;
    var undecided = 0;
    var rejected = -1;
    var clock = 0;
    var lastFrame = 0;
    var nextTick = 0;
    var frameIndex = -1;
    var cycle = -1;
    var seed = Date.now() >>> 0;
    var dark = { ink: '#ececee', idle: '#56565e', paper: '#0a0b10', red: '#c45770' };
    var light = { ink: '#171719', idle: '#c7c7cd', paper: '#ffffff', red: '#91304e' };
    var frameEnds = [3600, 7100, 10800, 14600, 18200];
    var openingExtension = 2300;
    var openingDuration = frameEnds[0] + openingExtension;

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
      edges.push({ from: source.id, to: target.id, exception: relation === 'attacks', lane: edges.length % 4 });
    }

    for (var row = 0; row < 5; row += 1) {
      for (var column = 0; column < 9; column += 1) {
        if (random() < 0.13) continue;
        nodes.push({
          id: nodes.length,
          x: 47 + column * 100 + (random() - 0.5) * 51,
          y: 35 + row * 66 + (random() - 0.5) * 50,
          supports: [], attacks: []
        });
        states.push({ active: false, withdrawn: false, changed: -Infinity });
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

    var evidenceOrder = evidenceNodes.map(function (node) { return node.id; });
    var frames = [[], [], [], [], []];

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
        states[id] = {
          active: active,
          withdrawn: !active && (previous.active || previous.withdrawn) && !controlled.has(id),
          changed: active === previous.active ? previous.changed : clock
        };
      });
    }

    function fieldHeight(x, y) {
      var time = reducedMotion.matches ? 0 : clock * 0.00085;
      return 12 * Math.sin(x * 0.018 + y * 0.020 - time)
        + 8 * Math.cos(y * 0.033 - x * 0.010 + time * 0.67);
    }

    function project(node) {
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

    function pulse(points, fraction) {
      var lengths = points.slice(1).map(function (point, i) {
        return Math.abs(point[0] - points[i][0]) + Math.abs(point[1] - points[i][1]);
      });
      var distance = fraction * lengths.reduce(function (total, length) { return total + length; }, 0);
      for (var i = 0; i < lengths.length; i += 1) {
        if (lengths[i] && distance <= lengths[i]) {
          var part = distance / lengths[i];
          context.fillRect(
            points[i][0] + (points[i + 1][0] - points[i][0]) * part - 1.5,
            points[i][1] + (points[i + 1][1] - points[i][1]) * part - 1.5,
            3, 3
          );
          return;
        }
        distance -= lengths[i];
      }
    }

    function draw() {
      var palette = document.documentElement.dataset.theme === 'dark' ? dark : light;
      context.clearRect(0, 0, view.width, view.height);
      drawField(palette);
      var pulseDuration = clock < openingDuration ? 530 : 260;
      edges.forEach(function (edge) {
        var source = states[edge.from];
        var target = states[edge.to];
        var blocked = edge.exception ? source.active : source.withdrawn || target.withdrawn;
        var color = blocked ? palette.red : source.active ? palette.ink : palette.idle;
        var points = linePoints(edge);
        context.beginPath();
        context.moveTo(points[0][0], points[0][1]);
        points.slice(1).forEach(function (point) { context.lineTo(point[0], point[1]); });
        context.strokeStyle = color;
        context.lineWidth = blocked || source.active ? 1 : 0.72;
        var age = clock - source.changed;
        var traveling = !reducedMotion.matches && (source.active || source.withdrawn) && age >= 0 && age < pulseDuration;
        context.globalAlpha = blocked ? 0.68 : traveling ? 0.66 : source.active ? 0.27 : 0.24;
        if (edge.exception || !traveling) context.setLineDash(edge.exception ? [3, 3.5] : [2, 2]);
        context.stroke();
        context.setLineDash([]);
        context.globalAlpha = 1;

        if (traveling) {
          context.fillStyle = color;
          pulse(points, age / pulseDuration);
        }
      });

      nodes.forEach(function (node) {
        var id = node.id;
        var state = states[id];
        var position = project(node);
        var x = position[0];
        var y = position[1];
        var isRed = state.withdrawn || (controlled.has(id) && state.active);
        var color = isRed ? palette.red : state.active ? palette.ink : palette.idle;
        var size = compact.matches ? 8 : 9;
        context.fillStyle = palette.paper;
        context.fillRect(x - size / 2, y - size / 2, size, size);
        context.strokeStyle = color;
        context.lineWidth = 1;
        context.globalAlpha = isRed ? 1 : state.active ? 0.78 : 0.56;
        context.strokeRect(x - size / 2, y - size / 2, size, size);
        if (state.active || state.withdrawn) {
          context.fillStyle = color;
          context.fillRect(x - 1.5, y - 1.5, 3, 3);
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
      draw();
    }

    function animate(now) {
      clock += Math.min(64, now - (lastFrame || now));
      lastFrame = now;
      if (clock >= nextTick) {
        var cycleDuration = frameEnds[frameEnds.length - 1];
        var cycleClock = Math.max(0, clock - openingExtension);
        var nextCycle = Math.floor(cycleClock / cycleDuration);
        if (nextCycle !== cycle) {
          cycle = nextCycle;
          evidenceOrder = shuffle(evidenceOrder);
          frames = [
            [],
            [evidenceOrder[0], evidenceOrder[1]],
            [evidenceOrder[1], evidenceOrder[2], evidenceOrder[3]],
            [evidenceOrder[3], evidenceOrder[4]],
            [evidenceOrder[5]]
          ];
        }
        var nextFrame = frameEnds.findIndex(function (end) { return cycleClock % cycleDuration < end; });
        if (nextFrame !== frameIndex) {
          frameIndex = nextFrame;
          evaluation = [];
        }
        propagate(frames[frameIndex]);
        nextTick = clock + (clock < openingDuration ? 515 : 245);
        draw();
      } else if (!reducedMotion.matches) {
        draw();
      }
      window.requestAnimationFrame(animate);
    }

    compact.addEventListener('change', resize);
    resize();
    window.requestAnimationFrame(animate);
  })();
</script>
