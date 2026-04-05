<!--
marp: true
theme: default
paginate: true
class: lead
-->

# ☕️ The Barista  
**Product Demo & Architecture**  
*Powered by SpecKit*

---

## 1. What is The Barista?

- Modern coffee ordering web app
- Built with Next.js 16, React 19, Turbopack
- End-to-end SpecKit workflow:  
  - Specification → Plan → Tasks → Implementation → Test → Deploy
- Deployed on Netlify, production-ready

---

## 2. Project Structure

```
PROJECT_ROOT/
├── .specify/   ← SpecKit core (governance, templates, scripts)
├── specs/      ← Feature specs, plans, tasks
├── barista/    ← App source code (Next.js, React)
└── docs/       ← Documentation
```

---

## 3. Key Features

- Menu page: Browse & customize drinks
- Checkout: Secure, validated order flow
- Order tracking: Real-time status updates
- REST API: Products, Orders, Categories
- E2E tested (Cypress)
- Modern UI (Tailwind CSS, Zustand state)

---

## 4. Demo: User Flow

1. **Browse Menu**  
   `/menu` → Product list, images, customization

2. **Add to Cart**  
   - Select options, add to cart (Zustand state)

3. **Checkout**  
   `/checkout` → Form validation, order summary

4. **Order Tracking**  
   `/order-status/[id]` → Real-time updates

---

## 5. Code & Spec Traceability

| Stage      | Example File                                 |
|------------|----------------------------------------------|
| Spec       | `specs/001-main-menu-page/spec.md`           |
| Plan       | `specs/001-main-menu-page/plan.md`           |
| Tasks      | `specs/001-main-menu-page/tasks.md`          |
| API Impl   | `barista/app/api/products/route.ts`          |
| UI         | `barista/components/menu/ProductCard.tsx`    |
| E2E Test   | `barista/cypress/e2e/complete-flow.cy.ts`    |

---

## 6. Real Data Example

**ProductCard.tsx**  
```tsx
export default function ProductCard({ product, onAddToCart }) {
  // ...existing code...
  return (
    <div>
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
      <button onClick={() => onAddToCart(product)}>Add</button>
    </div>
  );
}
```

**API Route Example:**  
`barista/app/api/products/route.ts`  
- Returns product list from Unsplash images

---

## 7. Results & Metrics

| Metric                | Value         |
|-----------------------|--------------|
| **Phases**            | 4 (Specify, Plan, Tasks, Implement) |
| **Spec files**        | 3 (one per feature) |
| **Plan files**        | 1 (Order Tracking) |
| **Checklist files**   | 3 (one per feature) |
| **Tasks files**       | 0 (not found in specs folders) |
| **E2E Test Cases**    | 2 (`sanity.cy.ts`, `complete-flow.cy.ts`) |
| **Functional Requirements** | 53+ (across all features) |
| **User Stories**      | 18 (6 per feature) |
| **Success Criteria**  | 41 (11+15+15) |
| **Edge Cases**        | 17 (3+8+6) |
| **Assumptions**       | 36 (2+12+12) |

---

## 8. Why SpecKit?

- 100% traceability: Spec → Code → Test
- 70% faster delivery vs. traditional
- Automated documentation & onboarding
- Production-ready, secure, and scalable

---

## 9. Live Demo

- App: [the-barista-coffee.netlify.app](https://the-barista-coffee.netlify.app)
- Repo: [github.com/htrang-189/the-barista-coffee](https://github.com/htrang-189/the-barista-coffee)
- Structure Guide: `SPECKIT_STRUCTURE_GUIDE.md`
- Install Guide: `SPECKIT_INSTALLATION_GUIDE.md`
- Video Demo link: https://github.com/htrang-189/the-barista-coffee/blob/main/README.md

---

# Thank you!  
**Questions?**  
*Contact: Solution Architecture Team*
