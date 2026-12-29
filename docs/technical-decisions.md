# Technical decisions

## 1. Design for the learner, not just the training material

**Decision:** Present manageable skill steps, visual supports, straightforward language, and focused pre-shift activities instead of dense training documents.

**Why:** The target users may benefit from fewer competing choices and more predictable interaction patterns. The interface is designed to support independence without assuming the same needs for every person.

**Trade-off:** More structured guidance requires deliberate content authoring and ongoing feedback from learners and coaches.

## 2. Separate practice from verified performance

**Decision:** Model in-app learning and observed workplace performance as distinct records.

**Why:** Completion of an interactive activity is not proof that the person can perform the corresponding work task independently. A direct observation pathway supports more meaningful documentation.

**Trade-off:** The coach needs a separate workflow, and the reporting model must preserve the distinction throughout.

## 3. Separate learner and coach experiences

**Decision:** Use role-appropriate interfaces and information presentation.

**Why:** A learner needs clear, encouraging, actionable feedback; a coach needs to document observations and prepare individualized support.

**Trade-off:** More than one interaction flow must be designed, maintained, and tested.

## 4. Review before sharing

**Decision:** Build review and approval into the reporting workflow rather than treating every generated report as ready for distribution.

**Why:** Reports may contain sensitive contextual information. Human review helps ensure that information is appropriate to the audience and purpose.

**Trade-off:** Review requires an additional step, but reduces the risk of oversharing and misinterpretation.

## 5. Keep the pilot manageable

**Decision:** Use a React/TypeScript frontend, Express backend, and SQLite persistence for the initial local pilot.

**Why:** This stack supports rapid iteration, typed frontend development, and a manageable development and testing environment.

**Trade-off:** Larger-scale deployments would require reassessing database concurrency, tenant boundaries, identity management, backups, and operational monitoring.
