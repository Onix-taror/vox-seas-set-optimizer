# Archive des outils de maintenance — Vox Seas Classic

Cette archive conserve les blocs retirés de l'interface publique de `classic/index.html` le 30 novembre 2026. Elle sert de référence pour restaurer ou réintégrer ces outils plus tard. Le contenu n'est pas chargé par le site public.

## Panneau de correction des emplacements inconnus

```html
<!-- Panneau d'alerte : Emplacements inconnus à corriger -->
    <section id="unknown-slots-panel" class="alert-panel hidden">
      <h3>⚠ Emplacements à corriger (<span id="unknown-slots-count">0</span> objet(s) avec slot inconnu)</h3>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Nom de l'objet</th>
              <th>Niveau</th>
              <th>Valeur brute <code>slot</code></th>
              <th>Assigner l'emplacement</th>
            </tr>
          </thead>
          <tbody id="unknown-slots-tbody"></tbody>
        </table>
      </div>
    </section>
```

## Ancienne interface Sets, alias et contrôle qualité

```html
<!-- ======================================================================
         ONGLET 3 : SETS & TABLE D'ALIAS
         ====================================================================== -->
    <section id="tab-sets" class="tab-content hidden">
      <div class="panel" style="margin-bottom: 1.5rem;">
        <div class="panel-title">
          <span>🏷️ Table d'alias des noms de sets (modifiable)</span>
          <button type="button" class="btn btn-sm" id="btn-reset-aliases">↺ Réinitialiser les alias automatiques</button>
        </div>
        <p style="font-size: 0.86rem; color: var(--text-muted); margin-bottom: 1rem;">
          Les noms bruts du JSON (anglais, français ou bruit OCR comme <code>ssi i—m—M— —— Golden Admiral Aurel!</code>) sont regroupés sous une clé canonique (par défaut le dernier ou l'avant-dernier mot commençant par une majuscule). Vous pouvez modifier librement le regroupement ci-dessous.
        </p>

        <!-- Formulaire d'ajout rapide d'alias -->
        <div class="toolbar-left" style="margin-bottom: 1rem;">
          <input type="text" id="new-alias-raw" placeholder="Nom brut exact dans le JSON..." style="min-width: 260px;" />
          <span>→</span>
          <input type="text" id="new-alias-canonical" placeholder="Nom de set canonique (ex: Noctis)" style="min-width: 220px;" />
          <button type="button" class="btn btn-primary btn-sm" id="btn-add-alias">+ Ajouter / Mettre à jour</button>
        </div>

        <div class="table-wrap" style="max-height: 300px; overflow-y: auto;">
          <table>
            <thead>
              <tr>
                <th>Nom brut dans le JSON</th>
                <th>Clé de set canonique</th>
                <th>Pièces associées</th>
                <th style="width: 90px;">Action</th>
              </tr>
            </thead>
            <tbody id="alias-tbody"></tbody>
          </table>
        </div>
      </div>

      <h3 style="font-size: 1.05rem; margin-bottom: 0.85rem;">📦 Aperçu des sets regroupés et leurs bonus</h3>
      <div id="sets-overview-grid" class="sets-cards-grid"></div>
    </section>

    <!-- ======================================================================
         ONGLET 4 : DONNÉES À VÉRIFIER & ÉDITION EN MÉMOIRE
         ====================================================================== -->
    <section id="tab-quality" class="tab-content hidden">
      <div class="panel">
        <div class="toolbar">
          <div>
            <h2 style="font-size: 1.1rem; font-weight: 700;">🔍 Contrôle automatique de cohérence (min = 80 % du max ±1 %) &amp; Warnings</h2>
            <p style="font-size: 0.85rem; color: var(--text-muted);">
              Modifiez directement les valeurs <code>min</code>, <code>max</code>, l'emplacement ou le nom du set. Les changements sont conservés en mémoire et appliqués immédiatement à l'optimiseur.
            </p>
          </div>
          <div class="toolbar-left">
            <label class="checkbox-row" style="margin: 0;">
              <input type="checkbox" id="chk-show-all-anomalies" checked />
              <span>Inclure les objets avec <code>warnings</code> (même si min/max = 80 %)</span>
            </label>
          </div>
        </div>

        <div id="quality-list"></div>
      </div>
    </section>
```

## Fonction de rendu des emplacements inconnus

```js
/**
     * Met à jour le panneau « Emplacements à corriger » si des objets ont un slot inconnu.
     */
    function renderUnknownSlotsPanel() {
      const unknowns = state.rawItems.filter((it) => inferNormalizedSlot(it.slot) === null);
      const panel = document.getElementById('unknown-slots-panel');
      const countEl = document.getElementById('unknown-slots-count');
      const tbody = document.getElementById('unknown-slots-tbody');

      if (unknowns.length === 0) {
        panel.classList.add('hidden');
        return;
      }

      panel.classList.remove('hidden');
      countEl.textContent = unknowns.length;

      tbody.innerHTML = unknowns
        .map(
          (it) => `
          <tr>
            <td><strong>${escapeHtml(displayItemName(it))}</strong></td>
            <td>${it.level ?? '?'}</td>
            <td><code>${escapeHtml(it.slot || 'vide')}</code></td>
            <td>
              <select class="fix-slot-select" data-uid="${it._uid}">
                <option value="">-- Choisir un emplacement --</option>
                ${VALID_SLOT_TYPES.map(
                  (s) => `<option value="${s}">${s.charAt(0).toUpperCase() + s.slice(1)}</option>`
                ).join('')}
              </select>
            </td>
          </tr>
        `
        )
        .join('');
    }
```

## Code de rendu de la table d'alias

```js
const aliasTbody = document.getElementById('alias-tbody');
      const setsGrid = document.getElementById('sets-overview-grid');

      // Compter combien d'objets utilisent chaque nom brut
      const rawCounts = {};
      for (const it of state.rawItems) {
        if (it.set && it.set.name && it.set.name.trim()) {
          const r = it.set.name.trim();
          rawCounts[r] = (rawCounts[r] || 0) + 1;
        }
      }

      const entries = Object.entries(state.setAliases).sort((a, b) => a[1].localeCompare(b[1]));
      aliasTbody.innerHTML = entries
        .map(
          ([rawName, canonName]) => `
          <tr>
            <td><code>${escapeHtml(rawName)}</code></td>
            <td>
              <input type="text" class="alias-edit-input" data-raw="${escapeHtml(rawName)}" value="${escapeHtml(canonName)}" style="width: 100%;" />
            </td>
            <td>${rawCounts[rawName] || 0} objet(s)</td>
            <td>
              <button type="button" class="btn btn-sm btn-del-alias" data-raw="${escapeHtml(rawName)}">Supprimer</button>
            </td>
          </tr>
        `
        )
        .join('');
```

## Contrôle des anomalies et édition des données

```js
function detectRatioAnomalies(item) {
      const anomalies = [];
      if (!item.stats) return anomalies;

      for (const [statName, pair] of Object.entries(item.stats)) {
        if (!Array.isArray(pair) || pair.length < 2) continue;
        const min = Number(pair[0]);
        const max = Number(pair[1]);
        const expectedMin = 0.8 * max;
        const tolerance = 0.01 * Math.abs(max);

        if (Math.abs(min - expectedMin) > tolerance + 1e-6) {
          const ratioPct = max !== 0 ? ((min / max) * 100).toFixed(1) : 'N/A';
          anomalies.push({
            stat: statName,
            min,
            max,
            expectedMin: Math.round(expectedMin * 100) / 100,
            ratioPct
          });
        }
      }
      return anomalies;
    }

    /**
     * Rendu de l'onglet 4 : Données à vérifier & Édition en mémoire.
     */
    function renderQualityTab() {
      const container = document.getElementById('quality-list');
      const includeWarnings = document.getElementById('chk-show-all-anomalies').checked;

      const flagged = [];
      let totalRatioIssues = 0;

      for (const item of state.rawItems) {
        const anomalies = detectRatioAnomalies(item);
        const hasWarn = Array.isArray(item.warnings) && item.warnings.length > 0;
        if (anomalies.length > 0) totalRatioIssues++;
        if (anomalies.length > 0 || (includeWarnings && hasWarn)) {
          flagged.push({ item, anomalies, hasWarn });
        }
      }

      document.getElementById('badge-quality').textContent = totalRatioIssues;

      if (flagged.length === 0) {
        container.innerHTML = `<p style="color: var(--accent-green); padding: 1rem 0;">✅ Aucune anomalie détectée selon les critères sélectionnés.</p>`;
        return;
      }

      container.innerHTML = flagged
        .map(({ item, anomalies }) => {
          const normSlot = inferNormalizedSlot(item.slot) || '';
          const anomalyBadges = anomalies
            .map(
              (a) =>
                `<span class="tag" style="border-color:var(--accent-red); color:#fca5a5;">
                  Écart ${a.stat} : ${a.min} / ${a.max} (${a.ratioPct}% au lieu de 80%, attendu ~${a.expectedMin})
                </span>`
            )
            .join(' ');

          const warnList =
            item.warnings && item.warnings.length > 0
              ? `<div style="font-size:0.78rem; color:#fde68a; margin-top:0.35rem;">⚠ Warnings JSON : ${escapeHtml(item.warnings.join(' | '))}</div>`
              : '';

          // Éditeurs inline pour chaque stat de l'objet
          const statEditors = Object.entries(item.stats || {})
            .map(([st, pair]) => {
              const isBad = anomalies.some((a) => a.stat === st);
              return `
                <div style="display:flex; align-items:center; gap:0.4rem; background:var(--bg-input); padding:0.35rem 0.55rem; border-radius:6px; border:1px solid ${isBad ? 'var(--accent-red)' : 'var(--border)'};">
                  <span style="font-size:0.8rem; font-weight:600; min-width:85px;">${st}</span>
                  <label style="font-size:0.75rem; color:var(--text-muted);">min</label>
                  <input type="number" step="any" class="edit-stat-input" data-uid="${item._uid}" data-stat="${st}" data-idx="0" value="${pair[0]}" style="width:76px; padding:0.2rem 0.35rem;" />
                  <label style="font-size:0.75rem; color:var(--text-muted);">max</label>
                  <input type="number" step="any" class="edit-stat-input" data-uid="${item._uid}" data-stat="${st}" data-idx="1" value="${pair[1]}" style="width:76px; padding:0.2rem 0.35rem;" />
                  <button type="button" class="btn btn-sm btn-auto-80" data-uid="${item._uid}" data-stat="${st}" title="Recalculer min = 80% de max">80%</button>
                </div>
              `;
            })
            .join('');

          return `
            <div style="background:var(--bg-card); border:1px solid var(--border); border-radius:var(--radius-md); padding:0.9rem; margin-bottom:0.85rem;">
              <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:0.5rem; margin-bottom:0.5rem;">
                <div>
                  <strong>${escapeHtml(displayItemName(item))}</strong>
                  <span class="tag">Niv. ${item.level ?? '?'}</span>
                  ${anomalyBadges}
                </div>
                <div style="display:flex; gap:0.5rem; align-items:center;">
                  <label style="font-size:0.78rem; color:var(--text-muted);">Slot :</label>
                  <select class="edit-item-slot" data-uid="${item._uid}" style="padding:0.25rem 0.45rem; font-size:0.8rem;">
                    <option value="">Inconnu</option>
                    ${VALID_SLOT_TYPES.map((s) => `<option value="${s}" ${normSlot === s ? 'selected' : ''}>${s}</option>`).join('')}
                  </select>
                  <label style="font-size:0.78rem; color:var(--text-muted);">Set :</label>
                  <input type="text" class="edit-item-set" data-uid="${item._uid}" value="${escapeHtml(item.set?.name || '')}" placeholder="Aucun set" style="width:180px; padding:0.25rem 0.45rem; font-size:0.8rem;" />
                </div>
              </div>
              ${warnList}
              <div style="display:flex; flex-wrap:wrap; gap:0.5rem; margin-top:0.65rem;">
                ${statEditors}
              </div>
            </div>
          `;
        })
        .join('');
    }
```

## Événement de correction des emplacements inconnus

```js
// 6. Correction des emplacements inconnus
      document.getElementById('unknown-slots-tbody').addEventListener('change', (e) => {
        if (e.target.classList.contains('fix-slot-select')) {
          const uid = Number(e.target.dataset.uid);
          const newSlot = e.target.value;
          const item = state.rawItems.find((x) => x._uid === uid);
          if (item && newSlot) {
            item.slot = newSlot.charAt(0).toUpperCase() + newSlot.slice(1);
            refreshAllViews();
            showToast(`Emplacement de « ${displayItemName(item)} » mis à jour (${item.slot})`);
          }
        }
      });
```

## Événements de modification des alias et de contrôle qualité

```js
// 8. Sets & Alias
      document.getElementById('btn-reset-aliases').addEventListener('click', () => {
        buildDefaultSetAliases(); saveUserSettings();
        refreshAllViews();
        showToast('Table d\'alias réinitialisée');
      });

      document.getElementById('btn-add-alias').addEventListener('click', () => {
        const raw = document.getElementById('new-alias-raw').value.trim();
        const canon = document.getElementById('new-alias-canonical').value.trim();
        if (!raw || !canon) {
          showToast('Veuillez saisir le nom brut et la clé canonique.');
          return;
        }
        state.setAliases[raw] = canon; saveUserSettings();
        document.getElementById('new-alias-raw').value = '';
        document.getElementById('new-alias-canonical').value = '';
        refreshAllViews();
        showToast(`Alias ajouté : ${raw} → ${canon}`);
      });

      document.getElementById('alias-tbody').addEventListener('change', (e) => {
        if (e.target.classList.contains('alias-edit-input')) {
          const raw = e.target.dataset.raw;
          state.setAliases[raw] = e.target.value.trim(); saveUserSettings();
          refreshAllViews();
        }
      });

      document.getElementById('alias-tbody').addEventListener('click', (e) => {
        if (e.target.classList.contains('btn-del-alias')) {
          const raw = e.target.dataset.raw;
          delete state.setAliases[raw]; saveUserSettings();
          refreshAllViews();
        }
      });

      // 9. Onglet Données à vérifier (édition directe en mémoire)
      document.getElementById('chk-show-all-anomalies').addEventListener('change', renderQualityTab);

      document.getElementById('quality-list').addEventListener('change', (e) => {
        const uid = Number(e.target.dataset.uid);
        const item = state.rawItems.find((x) => x._uid === uid);
        if (!item) return;

        if (e.target.classList.contains('edit-stat-input')) {
          const stat = e.target.dataset.stat;
          const idx = Number(e.target.dataset.idx);
          const val = Number(e.target.value);
          if (!Number.isNaN(val) && item.stats && Array.isArray(item.stats[stat])) {
            item.stats[stat][idx] = val;
            refreshAllViews();
            showToast(`Stat ${stat} mise à jour sur ${displayItemName(item)}`);
          }
        } else if (e.target.classList.contains('edit-item-slot')) {
          const s = e.target.value;
          item.slot = s ? s.charAt(0).toUpperCase() + s.slice(1) : '';
          refreshAllViews();
        } else if (e.target.classList.contains('edit-item-set')) {
          const newSetName = e.target.value.trim();
          if (!item.set) {
            item.set = { name: newSetName, pieces_3: [], pieces_6: [] };
          } else {
            item.set.name = newSetName;
          }
          if (newSetName && !state.setAliases[newSetName]) {
            state.setAliases[newSetName] = extractDefaultSetKey(newSetName);
          }
          refreshAllViews();
        }
      });

      document.getElementById('quality-list').addEventListener('click', (e) => {
        if (e.target.classList.contains('btn-auto-80')) {
          const uid = Number(e.target.dataset.uid);
          const stat = e.target.dataset.stat;
          const item = state.rawItems.find((x) => x._uid === uid);
          if (item && item.stats && Array.isArray(item.stats[stat])) {
            const maxVal = Number(item.stats[stat][1]) || 0;
            item.stats[stat][0] = Math.round(maxVal * 0.8 * 100) / 100;
            refreshAllViews();
            showToast(`Min recalculé à 80 % (${item.stats[stat][0]}) pour ${stat}`);
          }
        }
      });
```
