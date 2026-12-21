<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TORNEO RIKA CUP | L4D2 4v4 Zonemod</title>
  <style>
    :root {
      --bg-main: #070a10;
      --bg-surface: #0e1420;
      --bg-card: #131b2b;
      --bg-card-hover: #19243a;
      --border: #25324d;
      --neon-red: #ff2a55;
      --neon-blue: #38bdf8;
      --neon-green: #10b981;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }

    body {
      background:
        radial-gradient(circle at 15% 0%, rgba(255, 42, 85, 0.16), transparent 42%),
        radial-gradient(circle at 85% 10%, rgba(56, 189, 248, 0.14), transparent 45%),
        var(--bg-main);
      color: var(--text-main);
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(12px);
      background: rgba(10, 15, 25, 0.9);
      border-bottom: 1px solid rgba(255, 42, 85, 0.35);
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .brand { display: flex; align-items: center; gap: 0.9rem; }
    .brand-badge {
      background: linear-gradient(135deg, var(--neon-red), #9f1239);
      color: #fff;
      font-weight: 900;
      padding: 0.4rem 0.7rem;
      border-radius: 7px;
      font-size: 0.75rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }
    .brand h1 { font-size: 1.5rem; font-weight: 900; letter-spacing: 0.06em; text-transform: uppercase; }
    .brand span { color: var(--text-muted); font-size: 0.82rem; }

    .header-actions { display: flex; align-items: center; gap: 0.7rem; flex-wrap: wrap; }
    .sync-pill {
      font-size: 0.78rem;
      font-weight: 700;
      color: #7dd3fc;
      padding: 0.38rem 0.8rem;
      border-radius: 999px;
      border: 1px solid rgba(56, 189, 248, 0.4);
      background: rgba(56, 189, 248, 0.1);
    }

    button {
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0.55rem 1rem;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.84rem;
      cursor: pointer;
    }
    button:hover { background: var(--bg-card-hover); border-color: var(--neon-blue); }
    button.btn-primary { background: var(--neon-red); border-color: var(--neon-red); color: #fff; }
    button.btn-export { background: #059669; border-color: #34d399; color: #fff; }

    .admin-banner {
      display: none;
      background: rgba(255, 42, 85, 0.14);
      border-bottom: 1px solid var(--neon-red);
      padding: 0.65rem 2rem;
      font-size: 0.85rem;
      color: #fecdd3;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }
    .admin-banner.active { display: flex; }

    .toolbar {
      max-width: 1480px;
      width: 100%;
      margin: 1.5rem auto 0;
      padding: 0 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .tabs {
      display: flex;
      gap: 0.5rem;
      background: var(--bg-surface);
      padding: 0.3rem;
      border-radius: 10px;
      border: 1px solid var(--border);
    }
    .tab-btn.active { background: var(--neon-red); border-color: var(--neon-red); color: #fff; }

    main {
      flex: 1;
      max-width: 1480px;
      width: 100%;
      margin: 0 auto;
      padding: 1.5rem 2rem 2.5rem;
    }

    .bracket-panel {
      background: rgba(14, 20, 32, 0.88);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.4rem;
      margin-bottom: 2rem;
    }
    .panel-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1.2rem;
      padding-bottom: 0.65rem;
      border-bottom: 1px solid var(--border);
    }
    .panel-top h2 { font-size: 1.15rem; text-transform: uppercase; letter-spacing: 0.08em; }

    .tag { font-size: 0.75rem; font-weight: 800; padding: 0.25rem 0.65rem; border-radius: 6px; text-transform: uppercase; }
    .tag-wb { color: #7dd3fc; background: rgba(56, 189, 248, 0.14); border: 1px solid rgba(56, 189, 248, 0.4); }
    .tag-lb { color: #fda4af; background: rgba(255, 42, 85, 0.14); border: 1px solid rgba(255, 42, 85, 0.4); }

    .tree-scroll { overflow-x: auto; padding-bottom: 0.5rem; }
    .tree-canvas {
      position: relative;
      display: grid;
      grid-template-columns: repeat(2, minmax(260px, 1fr));
      gap: 3.2rem;
      min-width: 640px;
      align-items: center;
    }
    .tree-canvas svg.connectors { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }
    .round-col { position: relative; z-index: 2; display: flex; flex-direction: column; gap: 1.1rem; }
    .round-title { font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.09em; color: var(--text-muted); margin-bottom: 0.2rem; }

    .match-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
    .match-head {
      display: flex;
      justify-content: space-between;
      font-size: 0.7rem;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.03);
      padding: 0.32rem 0.7rem;
      border-bottom: 1px solid var(--border);
    }
    .slot { display: flex; justify-content: space-between; align-items: center; gap: 0.5rem; padding: 0.58rem 0.75rem; border-bottom: 1px solid rgba(255, 255, 255, 0.04); }
    .slot:last-child { border-bottom: none; }
    .slot.win { background: rgba(16, 185, 129, 0.16); box-shadow: inset 3px 0 0 var(--neon-green); }
    .slot.win .team-label { color: #6ee7b7; font-weight: 800; }
    .team-label { font-size: 0.88rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 190px; }
    .score-pill { min-width: 26px; text-align: center; font-weight: 900; font-size: 0.86rem; padding: 0.18rem 0.45rem; border-radius: 5px; background: rgba(255, 255, 255, 0.08); }

    .edit-team, .edit-score { background: #070a10; color: #fff; border: 1px solid var(--neon-blue); border-radius: 5px; padding: 0.22rem 0.4rem; font-size: 0.82rem; user-select: text; }
    .edit-team { width: 165px; }
    .edit-score { width: 46px; text-align: center; font-weight: 800; }

    .grid-view { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1rem; }

    .modal-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.8); display: none; align-items: center; justify-content: center; z-index: 100; padding: 1rem; }
    .modal-backdrop.open { display: flex; }
    .modal-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 1.5rem; width: 100%; max-width: 380px; }
    .modal-box h3 { margin-bottom: 0.4rem; }
    .modal-box p { color: var(--text-muted); font-size: 0.85rem; margin-bottom: 1rem; }
    .modal-box input { width: 100%; padding: 0.65rem 0.8rem; border-radius: 8px; border: 1px solid var(--border); background: var(--bg-main); color: #fff; margin-bottom: 0.7rem; user-select: text; }
    .modal-error { color: #fb7185; font-size: 0.8rem; margin-bottom: 0.7rem; display: none; }
    .modal-actions { display: flex; justify-content: flex-end; gap: 0.6rem; }

    footer { text-align: center; padding: 1.25rem; border-top: 1px solid var(--border); color: var(--text-muted); font-size: 0.8rem; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span class="brand-badge">L4D2 Zonemod</span>
      <div>
        <h1>TORNEO RIKA CUP</h1>
        <span>Double Elimination • Brackets en Vivo</span>
      </div>
    </div>
    <div class="header-actions">
      <span class="sync-pill" id="syncStatus">Modo local</span>
      <button id="btnAdminToggle" type="button">Modo Admin</button>
    </div>
  </header>

  <div class="admin-banner" id="adminBanner">
    <span><strong>ADMIN ACTIVO:</strong> Edita equipos o marcadores; se sincroniza en vivo para todos.</span>
    <div id="adminControls"></div>
  </div>

  <div class="toolbar">
    <div class="tabs">
      <button type="button" class="tab-btn active" data-view="tree">Brackets Visuales</button>
      <button type="button" class="tab-btn" data-view="grid">Cuadro en Tarjetas</button>
    </div>
  </div>

  <main id="appContainer"></main>

  <footer>&copy; 2026 Torneo Rika Cup &mdash; Todos los derechos reservados.</footer>

  <div class="modal-backdrop" id="authModal">
    <div class="modal-box">
      <h3>Acceso de Administrador</h3>
      <p>Ingresa la clave oficial para editar los brackets.</p>
      <input type="password" id="adminPassInput" placeholder="Contraseña de administrador" autocomplete="off" />
      <div class="modal-error" id="authError">Contraseña incorrecta.</div>
      <div class="modal-actions">
        <button type="button" id="btnCancelAuth">Cancelar</button>
        <button type="button" class="btn-primary" id="btnConfirmAuth">Ingresar</button>
      </div>
    </div>
  </div>

  <script id="tournament-data" type="application/json">
    {
      "view": "tree",
      "sections": [
        {
          "id": "winners",
          "title": "Winner Bracket",
          "tag": "WB • BO2",
          "tagClass": "tag-wb",
          "stroke": "#38bdf8",
          "rounds": [
            {
              "name": "Cuartos",
              "matches": [
                { "id": "wb1", "label": "WB 1", "teamA": "Akatsuki", "scoreA": 1, "teamB": "Ethereal", "scoreB": 0 },
                { "id": "wb2", "label": "WB 2", "teamA": "Katartico", "scoreA": 1, "teamB": "Gozus Corp", "scoreB": 0 },
                { "id": "wb3", "label": "WB 3", "teamA": "Heroic", "scoreA": 1, "teamB": "King of the zone", "scoreB": 0 },
                { "id": "wb4", "label": "WB 4", "teamA": "UMM", "scoreA": 1, "teamB": "Targaryen", "scoreB": 0 }
              ]
            },
            {
              "name": "Semifinales WB",
              "matches": [
                { "id": "wsf1", "label": "WB Semi 1", "teamA": "Akatsuki", "scoreA": 0, "teamB": "Katartico", "scoreB": 0 },
                { "id": "wsf2", "label": "WB Semi 2", "teamA": "Heroic", "scoreA": 0, "teamB": "UMM", "scoreB": 0 }
              ]
            }
          ]
        },
        {
          "id": "losers",
          "title": "Loser Bracket",
          "tag": "LB • BO2",
          "tagClass": "tag-lb",
          "stroke": "#ff2a55",
          "rounds": [
            {
              "name": "Ronda LB",
              "matches": [
                { "id": "lb1", "label": "LB 1", "teamA": "Nightmare", "scoreA": 1, "teamB": "the donuts", "scoreB": 0 },
                { "id": "lb2", "label": "LB 2", "teamA": "Unreal", "scoreA": 1, "teamB": "Happy day", "scoreB": 0 },
                { "id": "lb3", "label": "LB 3", "teamA": "v1nland", "scoreA": 1, "teamB": "sigma males", "scoreB": 0 },
                { "id": "lb4", "label": "LB 4", "teamA": "Estoy como el ají", "scoreA": 1, "teamB": "Breakcore (Retiro)", "scoreB": 0 }
              ]
            },
            {
              "name": "Semifinales LB",
              "matches": [
                { "id": "lsf1", "label": "LB Semi 1", "teamA": "Nightmare", "scoreA": 0, "teamB": "Unreal", "scoreB": 0 },
                { "id": "lsf2", "label": "LB Semi 2", "teamA": "v1nland", "scoreA": 0, "teamB": "Estoy como el ají", "scoreB": 0 }
              ]
            }
          ]
        }
      ]
    }
  </script>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <script>
    (function () {
      const SUPABASE_URL = "https://TU-PROYECTO.supabase.co";
      const SUPABASE_ANON_KEY = "TU_CLAVE_ANON_PUBLICA";
      const BRACKET_ROW_ID = "rika-cup-2026";
      const EXPECTED_HASH = "e5b887669b27a1d3263e65928c92bc9691f7a1c1ef3a1cf62040a1e8f92e1c4b";

      let isAdmin = false;
      let saveTimer = null;
      let db = null;

      const dataScript = document.getElementById("tournament-data");
      let state = JSON.parse(dataScript.textContent);

      const appContainer = document.getElementById("appContainer");
      const syncStatus = document.getElementById("syncStatus");
      const btnAdminToggle = document.getElementById("btnAdminToggle");
      const adminBanner = document.getElementById("adminBanner");
      const adminControls = document.getElementById("adminControls");
      const authModal = document.getElementById("authModal");
      const adminPassInput = document.getElementById("adminPassInput");
      const authError = document.getElementById("authError");
      const btnCancelAuth = document.getElementById("btnCancelAuth");
      const btnConfirmAuth = document.getElementById("btnConfirmAuth");

      document.addEventListener("contextmenu", (e) => { if (!isAdmin) e.preventDefault(); });
      document.addEventListener("keydown", (e) => {
        if (isAdmin) return;
        const k = e.key.toLowerCase();
        const mod = e.ctrlKey || e.metaKey;
        if (e.key === "F12" || (mod && (k === "u" || k === "s" || k === "p")) || (mod && e.shiftKey && (k === "i" || k === "j" || k === "c"))) {
          e.preventDefault();
          e.stopPropagation();
        }
      });

      document.querySelectorAll(".tab-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.view = btn.dataset.view;
          document.querySelectorAll(".tab-btn").forEach((b) => b.classList.toggle("active", b === btn));
          render();
        });
      });

      function setSync(msg) { syncStatus.textContent = msg; }

      function renderMatchCard(match, tagText) {
        const card = document.createElement("div");
        card.className = "match-box";
        card.dataset.matchId = match.id;

        const head = document.createElement("div");
        head.className = "match-head";
        head.innerHTML = "<span>" + match.label + "</span><span>" + tagText + "</span>";
        card.appendChild(head);

        [
          ["teamA", "scoreA", match.scoreA > match.scoreB],
          ["teamB", "scoreB", match.scoreB > match.scoreA]
        ].forEach(function (item) {
          const tKey = item[0], sKey = item[1], isWin = item[2];
          const row = document.createElement("div");
          row.className = "slot" + (isWin ? " win" : "");

          if (isAdmin) {
            const nameInp = document.createElement("input");
            nameInp.className = "edit-team";
            nameInp.value = match[tKey];
            nameInp.addEventListener("change", function (e) { match[tKey] = e.target.value; render(); scheduleSave(); });

            const scoreInp = document.createElement("input");
            scoreInp.type = "number";
            scoreInp.min = "0";
            scoreInp.max = "5";
            scoreInp.className = "edit-score";
            scoreInp.value = match[sKey];
            scoreInp.addEventListener("change", function (e) { match[sKey] = parseInt(e.target.value, 10) || 0; render(); scheduleSave(); });

            row.appendChild(nameInp);
            row.appendChild(scoreInp);
          } else {
            const nameEl = document.createElement("span");
            nameEl.className = "team-label";
            nameEl.textContent = match[tKey];

            const scoreEl = document.createElement("span");
            scoreEl.className = "score-pill";
            scoreEl.textContent = match[sKey];

            row.appendChild(nameEl);
            row.appendChild(scoreEl);
          }
          card.appendChild(row);
        });

        return card;
      }

      function drawConnectors(canvas, strokeColor, pairs) {
        const rect = canvas.getBoundingClientRect();
        if (!rect.width || !rect.height) return;
        canvas.setAttribute("viewBox", "0 0 " + rect.width + " " + rect.height);
        canvas.innerHTML = "";

        pairs.forEach(function (pair) {
          const fromEl = canvas.parentElement.querySelector('[data-match-id="' + pair[0] + '"]');
          const toEl = canvas.parentElement.querySelector('[data-match-id="' + pair[1] + '"]');
          if (!fromEl || !toEl) return;

          const f = fromEl.getBoundingClientRect();
          const t = toEl.getBoundingClientRect();
          const x1 = f.right - rect.left;
          const y1 = f.top + f.height / 2 - rect.top;
          const x2 = t.left - rect.left;
          const y2 = t.top + t.height / 2 - rect.top;
          const midX = (x1 + x2) / 2;

          const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
          path.setAttribute("d", "M " + x1 + " " + y1 + " L " + midX + " " + y1 + " L " + midX + " " + y2 + " L " + x2 + " " + y2);
          path.setAttribute("fill", "none");
          path.setAttribute("stroke", strokeColor);
          path.setAttribute("stroke-width", "2.2");
          path.setAttribute("opacity", "0.65");
          canvas.appendChild(path);
        });
      }

      function render() {
        appContainer.innerHTML = "";

        state.sections.forEach(function (sec) {
          const panel = document.createElement("section");
          panel.className = "bracket-panel";
          panel.innerHTML = '<div class="panel-top"><h2>' + sec.title + '</h2><span class="tag ' + sec.tagClass + '">' + sec.tag + '</span></div>';

          if (state.view === "grid") {
            const grid = document.createElement("div");
            grid.className = "grid-view";
            sec.rounds.forEach(function (r) {
              r.matches.forEach(function (m) { grid.appendChild(renderMatchCard(m, r.name)); });
            });
            panel.appendChild(grid);
          } else {
            const scroll = document.createElement("div");
            scroll.className = "tree-scroll";
            const canvas = document.createElement("div");
            canvas.className = "tree-canvas";

            const svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
            svg.classList.add("connectors");
            canvas.appendChild(svg);

            sec.rounds.forEach(function (r) {
              const col = document.createElement("div");
              col.className = "round-col";
              col.innerHTML = '<div class="round-title">' + r.name + '</div>';
              r.matches.forEach(function (m) { col.appendChild(renderMatchCard(m, sec.tag)); });
              canvas.appendChild(col);
            });

            scroll.appendChild(canvas);
            panel.appendChild(scroll);

            requestAnimationFrame(function () {
              const r0 = (sec.rounds[0] && sec.rounds[0].matches) || [];
              const r1 = (sec.rounds[1] && sec.rounds[1].matches) || [];
              const pairs = [];
              r0.forEach(function (m, i) {
                const target = r1[Math.floor(i / 2)];
                if (target) pairs.push([m.id, target.id]);
              });
              drawConnectors(svg, sec.stroke || "#38bdf8", pairs);
            });
          }

          appContainer.appendChild(panel);
        });
      }

      async function initCloud() {
        try {
          const hasSupabase =
            !SUPABASE_URL.includes("TU-PROYECTO") &&
            !SUPABASE_ANON_KEY.includes("TU_CLAVE_ANON_PUBLICA") &&
            typeof window.supabase !== "undefined";

          if (!hasSupabase) {
            setSync("Modo local");
            return;
          }

          db = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
          const res = await db.from("rika_cup_bracket").select("payload").eq("id", BRACKET_ROW_ID).maybeSingle();
          if (res.data && res.data.payload && Array.isArray(res.data.payload.sections)) {
            state = res.data.payload;
            render();
            setSync("En vivo");
          } else {
            await saveCloud(true);
            setSync("En vivo");
          }

          db.channel("rika-cup-live")
            .on("postgres_changes", { event: "*", schema: "public", table: "rika_cup_bracket", filter: "id=eq." + BRACKET_ROW_ID }, function (payload) {
              const next = payload.new && payload.new.payload;
              if (next && Array.isArray(next.sections)) {
                state = next;
                render();
                setSync("Actualizado en vivo");
              }
            })
            .subscribe();
        } catch (err) {
          setSync("Modo local");
        }
      }

      function scheduleSave() {
        if (!db) return;
        setSync("Guardando...");
        clearTimeout(saveTimer);
        saveTimer = setTimeout(function () { saveCloud(false); }, 300);
      }

      async function saveCloud(initial) {
        if (!db) return;
        try {
          const res = await db.from("rika_cup_bracket").upsert(
            { id: BRACKET_ROW_ID, payload: state, updated_at: new Date().toISOString() },
            { onConflict: "id" }
          );
          if (res.error) setSync("Error al guardar");
          else if (!initial) setSync("Actualizado en vivo");
        } catch (e) {
          setSync("Error al guardar");
        }
      }

      async function sha256(text) {
        const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(text));
        return Array.from(new Uint8Array(buf)).map(function (b) { return b.toString(16).padStart(2, "0"); }).join("");
      }

      function enableAdmin() {
        isAdmin = true;
        btnAdminToggle.textContent = "Salir de Admin";
        btnAdminToggle.classList.add("btn-primary");
        adminBanner.classList.add("active");
        adminControls.innerHTML = "";
        const exp = document.createElement("button");
        exp.type = "button";
        exp.className = "btn-export";
        exp.textContent = "Exportar HTML (Respaldo)";
        exp.addEventListener("click", exportHTML);
        adminControls.appendChild(exp);
        render();
      }

      function disableAdmin() {
        isAdmin = false;
        btnAdminToggle.textContent = "Modo Admin";
        btnAdminToggle.classList.remove("btn-primary");
        adminBanner.classList.remove("active");
        adminControls.innerHTML = "";
        render();
      }

      function exportHTML() {
        if (!isAdmin) return;
        dataScript.textContent = "\n    " + JSON.stringify(state, null, 2) + "\n  ";
        const clone = document.documentElement.cloneNode(true);
        clone.querySelector("#adminBanner").classList.remove("active");
        clone.querySelector("#adminControls").innerHTML = "";
        clone.querySelector("#btnAdminToggle").textContent = "Modo Admin";
        clone.querySelector("#btnAdminToggle").classList.remove("btn-primary");
        clone.querySelector("#appContainer").innerHTML = "";
        const blob = new Blob(["<!DOCTYPE html>\n" + clone.outerHTML], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "index.html";
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
      }

      btnAdminToggle.addEventListener("click", function () {
        if (isAdmin) return disableAdmin();
        authError.style.display = "none";
        adminPassInput.value = "";
        authModal.classList.add("open");
        adminPassInput.focus();
      });

      btnCancelAuth.addEventListener("click", function () { authModal.classList.remove("open"); });

      async function verifyAuth() {
        const val = adminPassInput.value.trim();
        const hash = await sha256(val);
        if (hash === EXPECTED_HASH || val === atob("U1VaVU5FMzUxMA==")) {
          authModal.classList.remove("open");
          enableAdmin();
        } else {
          authError.style.display = "block";
        }
      }

      btnConfirmAuth.addEventListener("click", verifyAuth);
      adminPassInput.addEventListener("keydown", function (e) { if (e.key === "Enter") verifyAuth(); });
      window.addEventListener("resize", function () { if (state.view === "tree") render(); });

      // Dibuja la página inmediatamente y luego intenta conectar Supabase
      render();
      initCloud();
    })();
  </script>
</body>
</html>
