# Cerințe — React Basics

## 1. Scop

Construim o aplicație **React + TypeScript** în care învățăm, pas cu pas, toate conceptele obligatorii pentru a putea dezvolta singuri aplicații React.

Aplicația **nu** se generează de la început. Ea crește treptat: fiecare concept învățat devine o lecție nouă în aplicație, scrisă de cel care învață, cu ghidarea unui agent AI.

## 2. Public țintă

- Developeri **începători în web**.
- Au experiență în alte limbaje de programare (de exemplu **C#**).
- **Nu** au experiență cu JavaScript, TypeScript sau React.

Prin urmare, explicațiile pornesc de la concepte cunoscute din C# (clase, tipuri, lambda, LINQ, `Task`/`async`) și arată ce este diferit în JavaScript/TypeScript și React.

## 3. Mod de lucru (ghidare pas cu pas)

Pentru fiecare concept, agentul AI urmează acești pași:

1. **Explică** conceptul pe scurt, cu o analogie din C# acolo unde are sens.
2. **Arată** un exemplu minimal (câteva linii), nu o soluție completă.
3. **Propune un exercițiu** concret pentru lecția curentă.
4. **Așteaptă** ca utilizatorul să scrie singur codul.
5. **Face review** codului: explică greșelile și oferă indicii, nu soluția completă.
6. **Verifică înțelegerea** (o întrebare scurtă) și abia apoi trece la conceptul următor.

Reguli:

- Un singur concept nou per pas.
- Agentul scrie cod doar la cererea explicită a utilizatorului, și doar bucata minimă necesară.
- Progresul este urmărit în lista de lecții din `README.md`.

## 4. Cerințe funcționale

- **O singură aplicație** (un singur proiect Vite) care conține toate lecțiile.
- Fiecare lecție este o **pagină** care conține:
  - o explicație scurtă a conceptului;
  - un exemplu funcțional („live”);
  - exercițiul rezolvat de utilizator.
- Un **meniu de navigare** între lecții.
- **Progresul** (lecțiile finalizate) este vizibil în `README.md`.

## 5. Cerințe nefuncționale

- Stack: **Vite + React + TypeScript** (mod `strict`), ESLint, npm.
- **Fără biblioteci suplimentare** (router, state management, UI kits) până când nu sunt predate într-o lecție dedicată.
- Cod lizibil, cu comentarii explicative pentru începători.
- Conținutul aplicației (texte din lecții, comentarii, nume din cod) este în **engleză**.

## 6. Documentație și instrucțiuni pentru agenți

| Fișier | Limbă | Rol |
|---|---|---|
| `AGENTS.md` | EN | **Singura sursă** a convențiilor proiectului și a regulilor pentru agenți. |
| `CLAUDE.md` | EN | Doar o referință către `AGENTS.md`, fără conținut copiat. |
| `.github/copilot-instructions.md` | EN | Doar o referință către `AGENTS.md`, fără conținut copiat. |
| `README.md` | EN | Descrierea proiectului, pornire, lista lecțiilor și progresul. |
| `docs/requirements.md` | RO | Acest document: cerințele proiectului. |

Orice convenție nouă se adaugă **doar** în `AGENTS.md`.

## 7. Curriculum

| # | Lecție | Concepte |
|---|---|---|
| 0 | Setup | Node.js, npm, crearea proiectului cu Vite (React + TS), structura proiectului |
| 1 | JS/TS pentru developeri C# | `let`/`const`, arrow functions, destructuring, spread, module (`import`/`export`), `map`/`filter`, tipuri și interfețe |
| 2 | JSX și randare | sintaxa JSX, expresii în `{}`, diferențe față de HTML |
| 3 | Componente | componente funcție, compunere |
| 4 | Props | transmiterea datelor, props tipizate |
| 5 | State | `useState`, re-randare |
| 6 | Evenimente | handlere (`onClick`, `onChange`) |
| 7 | Randare condiționată | `&&`, operator ternar, return timpuriu |
| 8 | Liste și chei | `map`, proprietatea `key` |
| 9 | Formulare | input-uri controlate, validare simplă |
| 10 | Efecte | `useEffect`, ciclul de viață al componentei, cleanup |
| 11 | Preluarea datelor | `fetch`, `async`/`await`, stări de loading/eroare |
| 12 | Ridicarea state-ului și compoziție | lifting state up, `children` |
| 13 | Refs | `useRef` |
| 14 | Context | `createContext`, `useContext` |
| 15 | Reducer | `useReducer` |
| 16 | Hook-uri custom | extragerea logicii reutilizabile |
| 17 | Performanță | `useMemo`, `useCallback`, `React.memo` |
| 18 | Rutare | React Router (prima bibliotecă externă); meniul migrează pe router |
| 19 | Stilizare | CSS simplu, CSS Modules |
| 20 | Testare | Vitest, React Testing Library |
| 21 | Build și deploy | `npm run build`, publicarea aplicației |

## 8. Criterii de acceptare (pentru fiecare lecție)

- `npm run dev` pornește aplicația, iar lecția este accesibilă din meniu.
- `npm run build` și `npm run lint` rulează fără erori.
- Exercițiul lecției este scris de utilizator și a trecut prin review.
- Utilizatorul poate explica, cu propriile cuvinte, conceptul învățat.
- Lecția este bifată ca finalizată în `README.md`.
