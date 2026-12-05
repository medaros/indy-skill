# Remplir le formulaire Indy pas à pas

Les exemples utilisent les outils du navigateur intégré (`mcp__Claude_Browser__*` : `navigate`, `find`, `computer`, `javascript_tool`, `browser_batch`). Avec Claude in Chrome, la démarche est la même avec les outils équivalents.

## 1. Ouvrir la facture

1. `navigate` vers `https://app.indy.fr/facturation/factures/creer-une-facture`. Si la page `/connexion` s'affiche, demander à l'utilisateur de se connecter.
2. **Client** : `find` « Sélectionner un client » → clic → taper le début du nom → `find` le nom exact → cliquer la **dernière** correspondance (celle de la liste ouverte).
3. **Titre** : `find` « Saisir votre titre » → clic → taper le titre.
4. Cliquer l'onglet **Items** en haut du formulaire, **pas** le bouton du bas.

## 2. Helpers JavaScript

À exécuter une fois avec `javascript_tool`, une fois sur l'onglet Items :

```js
// Liste ordonnée des champs du formulaire
window.__el = i => [...document.querySelector('form').querySelectorAll('input,[contenteditable=true]')][i];

// Index du premier champ de l'item k (0 pour le premier).
// Pour l'item k : nom=__b(k), nature=+1, description=+2, prix=+3, mode=+4, quantité=+5, unité=+6, TVA=+7, case=+8
window.__b = k => 3 + 9 * k;

// Bouton « Ajouter un item »
window.__add = () => { [...document.querySelectorAll('form button')].find(b => b.innerText.trim() === 'Ajouter un item').click(); };

// Choisir une option dans la liste Nature ouverte
window.__nat = (label = 'Prestation de service') => {
  const o = [...document.querySelectorAll('[role=listbox] [role=option], [role=listbox] li, [role=listbox] div')]
    .filter(e => e.innerText?.trim() === label && e.offsetParent);
  const t = o[o.length - 1];
  if (!t) return 'none';
  t.dispatchEvent(new MouseEvent('mousedown', { bubbles: true }));
  t.click();
  return 'clicked';
};

// Ouvrir une liste déroulante en simulant un vrai clic (un .click() ne suffit pas)
window.__open = el => {
  const r = el.getBoundingClientRect();
  const o = { bubbles: true, cancelable: true, clientX: r.x + 10, clientY: r.y + 5, view: window };
  ['pointerdown', 'mousedown', 'focus', 'pointerup', 'mouseup', 'click'].forEach(t =>
    t === 'focus' ? el.focus() : el.dispatchEvent(new (t.startsWith('pointer') ? PointerEvent : MouseEvent)(t, o)));
};

// Remplir la Nature de l'item k, avec jusqu'à 5 essais
window.__nature1 = async (k, label) => {
  const s = ms => new Promise(r => setTimeout(r, ms));
  const el = __el(__b(k) + 1);
  el.scrollIntoView({ block: 'center' });
  __open(el); await s(400);
  __nat(label); await s(500);
  return el.value;
};
window.__nature = async (k, label = 'Prestation de service') => {
  let v = __el(__b(k) + 1).value;
  for (let i = 0; i < 5 && !v; i++) v = await __nature1(k, label);
  return v;
};
```

Les index (`3 + 9 * k`) correspondent à la structure du formulaire au moment de l'écriture. Pour les revérifier, lister les champs :

```js
[...document.querySelector('form').querySelectorAll('input,[contenteditable=true]')]
  .map((e, i) => i + ' ' + (e.placeholder || e.getAttribute('aria-label') || e.name || e.tagName));
```

## 3. Un item = un `browser_batch`

Pour l'item `k`, enchaîner dans un seul `browser_batch` (25 actions au maximum) :

1. `javascript_tool` : `__add()` (sauf pour le premier item), puis `__el(__b(k)).focus()`.
2. `computer` `type` : le nom de l'item, puis `computer` `key` **Escape** pour fermer les suggestions.
3. `javascript_tool` : `__el(__b(k)+2).focus()` (Description).
4. Pour chaque ligne de la description : `type` la ligne, puis `key` Enter.
5. Texte en gras si besoin : `key` ctrl+b → `type` → `key` ctrl+b.
6. `javascript_tool` : `__el(__b(k)+3).focus()` → `key` ctrl+a → `type` le prix → `key` Tab.
7. Quantité, TVA ou mode s'ils diffèrent des valeurs par défaut : même méthode (focus, ctrl+a, type, Tab).
8. `javascript_tool` : `await __nature(k, 'Prestation de service')`, puis renvoyer le nom, le prix et la nature pour vérifier.

Ne jamais appuyer sur Entrée ailleurs que dans la Description.

## 4. Contrôle final

```js
(() => {
  const total = document.querySelector('form').querySelectorAll('input,[contenteditable=true]').length;
  const n = Math.floor((total - 3) / 9); // nombre d'items
  return [...Array(n).keys()].map(k => ({
    nom: __el(__b(k)).value,
    nature: __el(__b(k) + 1).value,
    prix: __el(__b(k) + 3).value,
    mode: __el(__b(k) + 4).value,
    qte: __el(__b(k) + 5).value,
    tva: __el(__b(k) + 7).value,
    enregistrer: __el(__b(k) + 8).checked,
  }));
})();
```

Comparer la somme des prix au total HT attendu. Vérifier l'onglet **Paiement** (délai, coordonnées bancaires).

## 5. Enregistrer en brouillon

`find` « Fermer » (en haut à droite) → clic → **« Enregistrer comme brouillon »**.

Jamais « Fermer sans sauvegarder », jamais « Valider la facture ». Vérifier ensuite que la facture apparaît dans la liste des brouillons avec le bon total.
