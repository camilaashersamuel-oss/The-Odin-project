### Quick Summary
This short but excellent thread focuses on **user experience** in form validation — not the technical “how” (HTML5 or JS), but the **human-centered “why” and “where”**.  
It pairs perfectly with the technical constraint validation we covered from MDN + SitePoint.

**Core Philosophy**  
Validation should **help users succeed**, not punish them. Show errors clearly, near the problem, and give positive feedback too. Never hide problems or block progress.

### Do’s and Don’ts (Direct from the Thread)

| # | Do / Don’t                              | Why It Matters                                                                 | Practical Tip |
|---|-----------------------------------------|--------------------------------------------------------------------------------|---------------|
| 1 | **✅ Show errors near the inputs**      | Users immediately see what’s wrong without hunting                        | Place error text **inline**, right below or beside the field |
|   | ❌ Don’t gather all errors in one place (top/bottom of form) | Users have to scroll and match errors to fields                       | Avoid summary lists unless you also highlight the fields |
| 2 | **✅ Keep the Submit button enabled**   | Users can click and discover issues — especially on long forms             | Let them submit → show all errors at once |
|   | ❌ Don’t disable the submit button      | Users who scroll past empty fields won’t know what to do next             | Never use `disabled` on submit until the very end |
| 3 | **✅ Provide positive feedback**        | Good UX isn’t just about errors — celebrate correct input                  | Green checkmark or border when field becomes valid |
| 4 | **✅ Use human language in error messages** | Technical jargon confuses users                                        | Bad: “Pattern mismatch” → Good: “Please enter a valid email address” |
| 5 | **✅ Use icons + color**                | Helps colorblind users notice errors                                      | Add ⚠️ or ❌ icon next to invalid fields |
| 6 | **✅ Don’t hide errors under icons**    | Users shouldn’t have to hover/tap to see the problem                      | Always show error text visibly |
| 7 | **✅ Show password rules upfront**      | Prevention > correction                                                   | Display rules (8+ chars, 1 number, etc.) **before** typing |
| 8 | **✅ Help users avoid mistakes**        | Real-time guidance is better than post-submission errors                  | Live validation on `input` or `blur` (not just on submit) |

### Bonus Links from the Thread
- **NN/g Group – 10 Design Guidelines for Reporting Errors in Forms**  
  https://www.nngroup.com/articles/errors-forms-design-guidelines/  
  (Highly recommended — covers accessibility and recovery patterns)
- Victor’s earlier thread on **“When to do the validation?”** (live vs on blur vs on submit)

### 2026 Updated Perspective
These rules are still **100% relevant** today:
- Modern CSS makes inline errors easy (`:invalid`, `:valid`, `+ .error` sibling selector).
- Tailwind + shadcn/ui or Bootstrap already follow many of these patterns.
- Accessibility tools (screen readers) love inline + `aria-describedby` linked errors.
- Mobile users especially benefit from **not** disabling the submit button.

### Quick Implementation Checklist (Combine with Previous Cheat Sheets)
- Use HTML5 `required`, `type="email"`, etc. for base validation
- Show errors **inline** with CSS `:invalid` + custom JS `setCustomValidity()`
- Never disable submit button
- Add green success states
- Show rules early (especially passwords)
- Test with real users or at least keyboard + colorblind mode

This thread is a perfect **UX companion** to:
- MDN Form Validation
- SitePoint Constraint Validation Guide
- Interneting Is Hard Forms tutorial

