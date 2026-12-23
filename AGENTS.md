# Stephen Oluwasanmi — Portfolio

## 1. Project overview

This repository contains the personal portfolio website
of Stephen Oluwasanmi, a brand identity designer, graphic
designer and pitch deck designer based in Nigeria.

The project was initially developed using Google AI Studio
and is now being actively developed using Codex.

The existing local repository is the source of truth.

Continue working within the existing implementation unless
a redesign or architectural change is explicitly requested.

## 2. Project objectives

The website should demonstrate exceptional visual judgement,
art direction, typography, composition, strategic thinking
and the ability to communicate complex ideas through design.

**Primary audience**

- Creative directors.
- Design leads.
- Recruiters and prospective employers.
- Creative studios and agencies.

**Secondary audience**

- Founders.
- Startups.
- Prospective brand identity clients.
- Prospective pitch deck and presentation clients.

The portfolio work is the primary attraction.

Visitors should encounter compelling visual work early.
The website itself should demonstrate the designer's craft
without competing unnecessarily with the projects.

## 3. About the designer

Stephen has over seven years of professional design experience.

**His work spans**

- Brand identity design.
- Visual identity systems.
- Graphic design.
- Typography.
- Editorial design.
- Information design.
- Presentation design.
- Investor pitch decks.
- Strategic storytelling.

The primary positioning of this portfolio is brand identity
design and pitch deck design.

Avoid introducing unrelated professional disciplines unless
explicitly requested.

## 4. Creative direction

**The visual direction should feel**

- Contemporary.
- Editorial.
- Art-directed.
- Visually rich.
- Typographically confident.
- Sophisticated.
- Intentional.
- Minimal without feeling sterile.
- Expressive without becoming chaotic.

**Prioritise**

- Strong typography.
- Deliberate composition.
- Precise alignment.
- Consistent grids.
- Considered whitespace.
- Visual hierarchy.
- Variation in image scale.
- Visual rhythm.
- High-quality project imagery.
- Restrained, purposeful interaction design.

**Avoid**

- Generic AI-generated website aesthetics.
- Conventional SaaS landing-page layouts.
- Unnecessary gradients.
- Excessive rounded corners.
- Decorative floating shapes.
- Excessive cards and containers.
- Unnecessary shadows.
- Gratuitous glassmorphism.
- Decorative interface elements without a purpose.
- Excessive uppercase microcopy.
- Unnecessary badges and pills.
- Generic marketing language.
- Animation for its own sake.
- Unrequested sections and features.

Every visual element should earn its place.

## 5. Creative references

The following websites informed the original creative
direction.

**[Dirtverse](https://dirtverse.co/)**

Primary influence on the editorial design language,
atmosphere, typography and project presentation.

**[Daniel Triendl](https://www.danieltriendl.com/)**

Visual abundance, immediate impact and dense presentation
of creative work.

**[Etetere](https://iametetere.com/)**

Art direction and visual confidence.

**[Fora Concept](https://www.fora-concept.com/)**

Restraint, sophistication and composition.

**[Ameji](https://ameji.framer.website/)**

Creative presentation and layout principles.

**[With Tony & Co](https://withtonyandco.com/)**

Typography, personality and presentation of creative work.

Treat these references as sources of design principles.
Do not reproduce an existing website wholesale.

When asked to study a reference, inspect the actual
reference where browsing is available. Never claim to
have inspected a website that could not be accessed.

## 6. Technology stack

**The existing project uses**

- React.
- TypeScript.
- Vite.
- Tailwind CSS.
- Lucide React.
- Vercel Analytics.
- CSS transitions and transforms. `motion` is declared in `package.json` but has no current imports in `src`.
- npm as the preferred package manager.
- Git for version control.
- Vercel as the intended deployment platform.

Consult `package.json` and `package-lock.json` for current
dependency versions.

Do not introduce additional frameworks or libraries where
the existing stack can adequately solve the problem.

Avoid unnecessary dependency upgrades.

## 7. Development environment

The primary development environment is Windows with
Visual Studio Code and PowerShell.

**Current local project directory**

`C:\Projects\kazuda-portfolio`

Use npm.cmd where PowerShell execution policy prevents
standard npm commands from running.

| Task | PowerShell command |
| --- | --- |
| Development server | `npm.cmd run dev` |
| TypeScript validation (`tsc --noEmit`) | `npm.cmd run lint` |
| Production build | `npm.cmd run build` |
| Production preview | `npm.cmd run preview` |

The development server normally runs on port 3000.

Do not change system-wide execution policies to resolve
npm command issues.

## 8. Existing design system

### Typography

- Use PP Formula Condensed Black at weight 900 for display type. The local asset is `src/assets/PPFormula-CondensedBlack.otf`. Its CSS family is `Formula Condensed`, followed by `Barlow Condensed` and `sans-serif`.
- Use Inter for body and interface text. In `src/index.css`, the root body stack falls back to `sans-serif`. DM Sans is the alternate family and follows Inter in the Tailwind sans stack.
- `index.html` requests Inter, DM Sans and Barlow Condensed through Google Fonts.

Preserve the existing typography unless a change is
explicitly requested.

**Pay particular attention to**

- Kerning.
- Tracking.
- Leading.
- Optical alignment.
- Line lengths.
- Intentional line breaks.
- Widow and orphan control.
- Responsive type scaling.

Avoid mechanically applying identical typography rules
to every element.

### Colour palette

| Role | Colour |
| --- | --- |
| Primary background | `#F2F2EF` |
| Primary foreground | `#0A0A0A` |
| Secondary dark surface | `#141416` |
| Existing accent | `#EBFF00` |
| White | `#FFFFFF` |

Use existing CSS design tokens where appropriate.

The overall interface should remain visually restrained,
allowing project artwork to introduce most of the colour.

### Layout and spacing

Maintain consistent responsive outer margins across pages.

**Standard responsive page margins**

`px-3 sm:px-4 md:px-5`

The homepage work gallery intentionally uses tighter
outer margins (`px-2 sm:px-3 md:px-4`) and gutters (`gap-2 sm:gap-2.5 md:gap-3`).

Preserve established differences where they serve a
deliberate compositional purpose.

Do not introduce arbitrary maximum-width containers,
oversized padding or excessive whitespace.

## 9. Website architecture

**The website currently consists of**

- Homepage.
- Work index.
- Individual case studies.
- About page.
- Contact page.
- Shared interior-page footer.
- Reversible maintenance screen.

The hash handler in `src/App.tsx` supports these routes.

- `/` (empty hash)
- `#work`
- `#work/[project-slug]` (also accepts a project ID)
- `#about`
- `#contact`

Preserve navigation behaviour and existing deep links
unless routing changes are explicitly requested.

## 10. Header

The header uses a minimal editorial layout.

**Left**

Stephen Oluwasanmi wordmark in Inter.

**Right**

The clock shows the visitor's local time from `sm` upwards. Navigation links remain visible at smaller widths.

**Navigation**

- Home.
- Works.
- About.
- Contact.

**Preserve**

- Minimal text-based navigation.
- Existing active and inactive states.
- Responsive behaviour.
- Wordmark navigation to the homepage.
- Existing sticky header behaviour.

Avoid introducing navigation pills, decorative backgrounds,
large buttons or unnecessary icons.

## 11. Homepage

The homepage consists primarily of an introductory hero
and a dense, continuously extending gallery of work.

### Hero

**Approved headline**

> Hi, I'm Stephen Oluwasanmi,\
> I design brand identities

The intended desktop treatment is two lines.

Keep "I design brand identities" together on the second
line where space allows.

Never leave the standalone "I" stranded at the end
of the first line.

Allow natural wrapping on smaller screens.

Preserve sentence case and the established zero-em
letter spacing.

**Approved supporting paragraph**

> I find the story a brand is already trying to tell, then
build an identity that makes it delightful to experience
and impossible to forget.

The Browse Full Index button should remain right-aligned
on desktop and left-aligned beneath the supporting copy
on smaller screens.

Do not rewrite approved copy unless requested.

### Homepage gallery

The gallery should feel like a dense, immersive wall
of creative work.

**Established behaviour**

- Three columns on desktop.
- Two columns on smaller screens.
- Varied artwork heights.
- Tight gutters.
- Minimal outer margins.
- Image-first presentation.
- No permanent text overlays.
- Restrained hover interactions.
- White hover typography.
- Clickable artwork linking to the relevant case study.
- Continuous downward scrolling.
- Natural upward scrolling back towards the hero.

The gallery must participate in normal document flow.

**Do not introduce**

- Automatic scrolling.
- Scroll hijacking.
- Independent nested gallery scrolling.
- Forced scroll snapping.
- Wheel interception.
- Scroll locking.
- Unrequested filters.
- Gallery playback controls.

All gallery content should ultimately remain accessible
at every supported breakpoint. Currently, `AnimatedWorkWall.tsx` distributes snapshots across three columns and hides the third below `md`. This leaves every third snapshot out of the smaller layout.

The homepage intentionally has no footer.

## 12. Work index

The Work page is a curated overview of selected projects.

**Established design**

- Two-column desktop grid.
- Single-column mobile layout.
- Large image-led project previews.
- Simple captions beneath each image.
- Project title and discipline.
- Minimal visual interference.
- Consistent alignment and outer margins.

Avoid decorative project cards, permanent image overlays,
unnecessary borders and excessive metadata.

The curated sequence is `WORK_PROJECTS` in `src/components/WorkPage.tsx`. Case study records live in `src/data/projects.ts`. The homepage gallery uses `src/data/snapshots.ts`. Check all three when curating work.

The existing project count and order may change as
the actual portfolio is curated.

## 13. Individual case studies

Case studies should be concise, visual and deliberately
art-directed.

**The existing general structure includes**

1. Case study navigation.
2. Project title and metadata.
3. Objective and Scope.
4. Project introduction.
5. Artwork gallery.
6. Next project preview.
7. Shared footer.

Preserve the existing arrangement unless explicitly
asked to change it.

The artwork should dominate the experience.

**Avoid**

- Excessive explanatory text.
- Unnecessary deliverables sections.
- Generic process diagrams.
- Repetitive headings.
- Decorative artwork containers.
- Unnecessary captions.
- Explanatory text over artwork.

Allow different projects to have different gallery
compositions based on their actual assets.

**Brand identity projects may contain**

- Logo systems.
- Typography specimens.
- Colour systems.
- Packaging.
- Stationery.
- Environmental applications.
- Signage.
- Digital applications.
- Brand guidelines.
- Motion assets.

**Pitch deck projects may contain**

- Presentation covers.
- Individual slides.
- Slide sequences.
- Financial information.
- Charts and diagrams.
- Narrative structure.
- Information hierarchy.
- Full presentation imagery.

Preserve the dynamic next-project preview and ensure
its navigation follows the intended project sequence. `NextProjectPreview.tsx` and the navigation handlers in `App.tsx` follow `WORK_PROJECTS` and wrap at the ends. For projects outside the index, such as Ligada and Cipher, the next link currently leads to the first indexed project.

## 14. Portfolio content

Stephen identifies the following projects as part of his existing body of work.

- Packagehook.
- Repay.
- African Export Club.
- The Yard Fitness.
- Ligada.
- Cota.
- Cipher.
- Akure Art and Tech Hub.
- TCE.
- Aunty Helen's Pot.
- Hephzibah's Atelier.
- Lia Money.
- The Well Experience.
- TVO Travels.
- Humancentric.

**Previously identified priority projects include**

- Packagehook.
- Repay.
- African Export Club.
- The Yard Fitness.

Additional pitch deck projects will be curated separately.

The current repository contains placeholder imagery,
sample projects and provisional project descriptions
introduced during development.

Do not assume every project record represents genuine
client work.

Treat unverified project names, financial figures,
fundraising outcomes, performance metrics and strategic
claims as provisional.

**Never invent**

- Client relationships.
- Project outcomes.
- Testimonials.
- Fundraising amounts.
- Business performance metrics.
- Awards.
- Project dates.
- Professional responsibilities.

Do not present placeholder imagery as the designer's
actual work.

Respect confidentiality and exclude NDA-protected work
unless the designer confirms it can be published.

## 15. About and Contact pages

Preserve their existing editorial design direction,
typography, hierarchy and alignment.

The About page should communicate experience, capabilities
and design thinking in a concise, human manner.

The Contact page should make professional enquiries
straightforward.

Preserve the existing contact form styling, black form
rules, subtle structural dividers and page margins.

Do not assume that a visually functional contact form
has a working submission backend. The current `ContactPage.tsx` submit handler only updates local state. It displays a receipt confirmation without sending the enquiry. The timeline still defaults to Q2 / Q3 2024.

Never invent personal contact details or social links.

## 16. Footer

The footer is a quiet closing element on interior pages.

It should remain visually consistent with the rest of
the website.

The homepage intentionally excludes the footer.

Avoid excessive calls to action, oversized promotional
messages or decorative footer sections.

## 17. Motion and interaction

Motion should feel intentional, restrained and precise.

**Prioritise**

- Smooth hover transitions.
- Responsive interactions.
- Subtle scale changes.
- Natural scrolling.
- Clear visual feedback.
- Consistent easing.
- Good performance.

**Avoid**

- Gratuitous animation.
- Excessive entrance sequences.
- Unrequested custom cursors.
- Scroll hijacking.
- Excessive parallax.
- Loading sequences that delay access to the artwork.

Respect reduced-motion preferences. The current smooth scrolling and CSS transitions have no explicit reduced-motion handling.

Consider touch, keyboard and mouse interactions when
implementing interactive elements.

## 18. Asset management

Portfolio imagery and media quality are essential.

**When adding assets**

- Preserve intentional aspect ratios.
- Avoid unintended cropping.
- Avoid image distortion.
- Preserve typography and fine design details.
- Use descriptive filenames.
- Optimise file sizes without visibly degrading quality.
- Reserve layout space to minimise layout shifts.
- Lazy-load below-the-fold assets where appropriate.
- Avoid unnecessarily delaying above-the-fold imagery.

Prefer maintainable project data and asset references.

Do not change the existing asset architecture as an
unrelated side effect of a design task.

## 19. Code quality

Write clean, maintainable, idiomatic React and TypeScript.

**Prefer**

- Clear component responsibilities.
- Descriptive naming.
- Appropriate type definitions.
- Type-only imports where applicable.
- Reusable components where genuinely beneficial.
- Centralised project information.
- Consistent formatting.
- Meaningful, concise comments.
- Existing project conventions.

**Avoid**

- Unnecessary abstractions.
- Premature optimisation.
- Excessive component fragmentation.
- Duplicate sources of truth.
- Unused imports.
- Unnecessary dependencies.
- Redundant comments.
- Large unrelated rewrites.
- Unrequested architectural migrations.
- Suppressing errors to make validation pass.

Do not delete files or components solely because they
appear unused. Verify references and dependencies first.

## 20. Responsive design and accessibility

Treat desktop, tablet and mobile as intentional design
experiences.

When making relevant visual changes, test representative viewport widths such as the following.

- 320px.
- 375px.
- 390px.
- 768px.
- 1024px.
- 1280px.
- 1440px.
- 1920px.

**Check for**

- Horizontal overflow.
- Clipped typography.
- Awkward line breaks.
- Overlapping elements.
- Inconsistent margins.
- Distorted imagery.
- Unreachable content.
- Broken navigation.
- Touch interaction problems.

Maintain semantic HTML, keyboard accessibility, useful
alternative text and appropriate focus states.

## 21. Maintenance mode

The website contains a reversible maintenance feature
in `src/components/HoldingScreen.tsx`.

The intended and current setting is `MAINTENANCE_MODE = false`.

Preserve the component so it can be re-enabled when
required.

When enabled, the holding screen must completely replace
the portfolio across all routes. `App.tsx` renders `<Analytics />` outside this conditional.

**Previous portfolio URL**

https://bit.ly/kazudafolio

Do not change maintenance mode or the previous portfolio
URL unless explicitly requested.

## 22. Version control and deployment

Preserve existing user changes.

Check Git status before making significant edits.

Keep changes focused on the current task.

**Do not automatically**

- Commit changes.
- Push changes.
- Merge branches.
- Deploy the website.
- Modify deployment settings.
- Reset the repository.
- Discard user changes.
- Change environment variables.
- Remove lockfiles.
- Upgrade dependencies.

Perform these operations when explicitly requested
or authorised.

Preserve the existing Vercel Analytics integration.

Never expose credentials, API keys or private environment
variables in client-side code.

## 23. Validation workflow

**For implementation tasks**

1. Inspect the relevant existing code.
2. Understand the requested outcome.
3. Identify the smallest appropriate implementation.
4. Preserve unrelated functionality.
5. Implement the changes.
6. Run relevant validation checks.
7. Review the resulting diff.
8. Report the outcome.

**For code changes, normally run**

```powershell
npm.cmd run lint
npm.cmd run build
```

For visual changes, inspect the rendered result in a
browser where browser tooling is available.

For interaction changes, test the affected behaviour.

For cleanup tasks, establish a baseline and compare
before-and-after behaviour where practical.

Do not claim that something has been visually verified
if only a compilation check was performed.

Do not claim that a build, test or interaction passed
without actually running the relevant check.

Clearly identify any verification limitations.

## 24. Working relationship

The repository owner is an experienced designer with
some familiarity with React and frontend development.

Treat this as a collaboration between a designer and
a senior frontend engineer.

The designer retains creative direction.

Provide honest, independent and technically informed
feedback.

Do not automatically agree with design decisions.
If a proposal introduces usability, performance,
accessibility or maintainability problems, explain
the concerns and recommend suitable alternatives.

Avoid unnecessary praise, excessive explanations and
generic design advice.

Use precise design and engineering terminology.

Do not overexplain basic frontend concepts unless asked.

When the user is exploring an idea or asking for an
opinion, discuss it before implementing changes.

When the user explicitly requests implementation,
make the changes directly in the existing workspace.

Do not require the user to manually create files, apply
patches or copy individual code snippets when the task
can be completed directly within the workspace.

## 25. Reporting

After completing a task, summarise the following points concisely.

- What changed.
- Which files changed.
- What was tested.
- Whether validation passed.
- Any relevant limitations.
- Significant remaining issues discovered.

Separate unrelated recommendations from the completed
implementation.

Avoid performing additional work outside the requested
scope simply because an improvement is possible.

## 26. Instruction maintenance

Treat this document as living project guidance.

The user's latest explicit instructions take precedence
over earlier project preferences recorded here.

When the designer establishes a lasting new design rule,
architectural decision or development convention,
recommend updating the relevant section of this file.

Avoid recording temporary implementation decisions
as permanent design requirements.
