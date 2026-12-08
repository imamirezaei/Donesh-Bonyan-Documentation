<a name="en"></a>

# Knowledge-Based Software Dossier Skills

Five Agent Skills for preparing an Iranian knowledge-based software dossier. Start with `/setup` to describe the product and share sources. The agent reviews the evidence, recommends an official product group and row, proposes a structure for the documentation, and prepares PDF attachments followed by copy-ready portal text. The skills and command instructions are in English. The working templates and assessment references are in Persian.

[نسخهٔ فارسی](#fa)

## Start with `/setup`

Open this repository as an agent project and run `/setup` in Claude Code, OpenCode, or Gemini CLI. In Codex, invoke `$daneshbonyan` or select it from `/skills` in the CLI and ask it to run setup. The agent starts with what the product does and what you can share, asking one question at a time and using information you've already supplied. Once it has enough to start the review, it recommends a product group and proposes the document structure.

> What sources do you have that we can review for this product? For example, Git repositories, product landing pages or a sitemap, the blog or academy, and the help center. A link or file path is enough to start.

You can also share a dashboard or demo, developer and API documentation, architecture and deployment notes, test results, an authorized read-only export, and the portal form or screenshots.

## What the agent prepares

1. **A recommended product group and row.** The agent checks the official catalogue and assessment criteria. It gives the official title and code, cites the applicable reference, and explains how the product fits.
2. **A review of the supplied sources.** It reads the repositories, landing pages, and supporting materials to understand the product, its modules, and how its main processes work. It uses that evidence to confirm or refine the recommendation.
3. **A proposed dossier structure.** It lists the suggested PDF attachments, what each will cover, the evidence and diagrams to include, and the portal fields each PDF supports.
4. **PDFs, then portal text.** It creates and checks the PDFs, then writes copy-ready text using the actual field labels and places the exact attachment filename next to each field.

## Skills and commands

| Skill | Claude Code, OpenCode, Gemini CLI | Codex |
|---|---|---|
| [Dossier lead](.agents/skills/daneshbonyan/SKILL.md) | `/setup` from intake to the recommendation and PDF outline, or `/daneshbonyan` for the whole workflow | `$daneshbonyan` |
| [Assessment criteria](.agents/skills/daneshbonyan-criteria/SKILL.md) | `/daneshbonyan-criteria` | `$daneshbonyan-criteria` |
| [Evidence collection](.agents/skills/daneshbonyan-evidence/SKILL.md) | `/daneshbonyan-evidence` | `$daneshbonyan-evidence` |
| [Team interview](.agents/skills/daneshbonyan-interview/SKILL.md) | `/daneshbonyan-interview` | `$daneshbonyan-interview` |
| [PDFs and form text](.agents/skills/daneshbonyan-documents/SKILL.md) | `/daneshbonyan-documents`, or `/daneshbonyan-review` for existing files | `$daneshbonyan-documents` |

For targeted work, add the files, links, or scope after the command name.

## Agent discovery paths

The shared instructions live in `.agents/skills/<name>/SKILL.md`. The command files read these instructions, and the five native Claude Code skill directories in `.claude/skills/` link to the same folders.

| Agent | Skill and command discovery |
|---|---|
| Codex | Picks up `.agents/skills/`. Use `$<name>` or the `/skills` menu. [Codex documentation](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) |
| Claude Code | Discovers five native skills in `.claude/skills/` and can invoke them with `/`. The `.claude/commands/` directory also provides shortcuts, including the review command. [Claude Code documentation](https://code.claude.com/docs/en/skills#choose-where-skills-load) |
| OpenCode | Discovers skills in `.agents/skills/` and commands in `.opencode/commands/`. [Skills](https://opencode.ai/docs/skills/) · [Commands](https://opencode.ai/docs/commands/) |
| Gemini CLI | Discovers skills in `.agents/skills/` and TOML commands in `.gemini/commands/`. [Skills](https://geminicli.com/docs/cli/skills/) · [Commands](https://geminicli.com/docs/cli/custom-commands/) |
| GitHub Copilot in VS Code | Place the complete skill folders in the project's `.github/skills/`. Discovery and invocation depend on the selected harness. [VS Code Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |
| Other Agent Skills hosts | Keep the five complete skill folders together in the host's skill directory, including bundled assets and references. [Agent Skills specification](https://agentskills.io/specification) |

### Install the skills in another project

Once this repository is published, run the following command from the target project's root and select your agent. Install all five skills together so the lead skill can find the specialist skills. [Skills CLI installation guide](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```bash
npx skills add imamirezaei/Donesh-Bonyan-Documentation --skill '*'
```

This installs the skill folders and their bundled materials. To use the native slash commands, copy `.agents/skills/` and the target agent's command directory with the same relative paths as in this repository.

If your Git checkout does not support symlinks, copy all five complete skill folders to the target project's `.claude/skills/` directory or add `--agent claude-code --copy` to the installation command.

## Templates and PDF guide

- [Project intake and source inventory](.agents/skills/daneshbonyan/assets/project-intake.md)
- [Product group, row, and criteria matrix](.agents/skills/daneshbonyan-criteria/assets/criteria-matrix.md)
- [Claims, evidence, and operational metrics register](.agents/skills/daneshbonyan-evidence/assets/evidence-register.md)
- [Interview and evidence gaps log](.agents/skills/daneshbonyan-interview/assets/interview-log.md)
- [Portal fields and attachment filenames](.agents/skills/daneshbonyan-documents/assets/form-fields.md)
- [Technical dossier outline](.agents/skills/daneshbonyan-documents/assets/technical-dossier.md)
- [PDF rendering and verification](.agents/skills/daneshbonyan-documents/references/render-pdf.md)
- [Review and handoff checklist](.agents/skills/daneshbonyan-documents/assets/release-checklist.md)

## Assessment reference PDFs

The assessment criteria skill includes four Persian PDFs. It accesses them by relative path. The [reference guide](.agents/skills/daneshbonyan-criteria/references/README.md) explains when to consult each PDF and how to cite its pages.

- [Knowledge-Based Goods and Services Catalogue, ninth edition, Winter 1404](.agents/skills/daneshbonyan-criteria/references/knowledge-based-goods-services-catalogue-ed9-winter-1404.pdf)
- [Detailed Assessment Criteria](.agents/skills/daneshbonyan-criteria/references/detailed-assessment-criteria.pdf)
- [ICT and Software Assessment Criteria](.agents/skills/daneshbonyan-criteria/references/ict-software-assessment-criteria.pdf)
- [Legal Documents and Regulations](.agents/skills/daneshbonyan-criteria/references/legal-documents-and-regulations.pdf)

These files are reference snapshots. Check the applicable edition and date against the authoritative source and current form before making a filing decision.

## Diagram design

Optionally add **Diagram Design** to create system overviews, sequence diagrams, state diagrams, and workflows spanning multiple roles. Choose a diagram type that answers the question on the page and check the label size in the final A4 output. [Diagram Design repository and installation options](https://github.com/cathrynlavery/diagram-design#install)

Diagram Design documents the following optional installation command.

```bash
npx skills add cathrynlavery/diagram-design
```

## Working with a real dossier

Fill in the templates in the team's authorized workspace. Keep credentials, client information, and real dossier documents outside the public template repository. Verify product categories and mandatory documents against the latest applicable official sources and the current portal form.

---

<a name="fa"></a>

[English version](#en)

# اسکیل‌ست مستندسازی پروندهٔ دانش‌بنیان نرم‌افزار

پنج Agent Skill برای تهیهٔ مستندات دانش‌بنیان نرم‌افزار. با `/setup` محصول و منابع را معرفی می‌کنید. Agent شواهد را بررسی می‌کند، گروه و ردیف پیشنهادی را می‌گوید، ساختار مستندات را پیشنهاد می‌دهد و بعد از ساخت PDFها متن قابل کپی فرم را می‌نویسد. دستورهای اسکیل و فرمان‌ها انگلیسی‌اند و قالب‌ها و منابع ارزیابی فارسی‌اند.

## شروع با `/setup`

مخزن را در Agent خود به‌عنوان پروژه باز کنید و در Claude Code، OpenCode یا Gemini CLI فرمان `/setup` را بزنید. در Codex با `$daneshbonyan` شروع کنید یا در CLI آن را از منوی `/skills` انتخاب کنید و بخواهید setup را اجرا کند. Agent از کاربرد محصول و منابع قابل بررسی شروع می‌کند، در هر نوبت یک سؤال می‌پرسد و از اطلاعاتی که قبلاً داده‌اید استفاده می‌کند. وقتی منابع برای شروع بررسی کافی باشد، گروه محصول و ساختار مدارک را پیشنهاد می‌دهد.

> برای بررسی محصول، چه منابعی در اختیار دارید که بتوانیم ببینیم؟ مثلاً ریپوهای Git، لندینگ‌های محصول یا نقشهٔ سایت، بلاگ یا آکادمی و هلپ‌سنتر. فعلاً لینک یا مسیر فایل کافی است.

پنل یا دمو، مستندات توسعه‌دهندگان و API، مستند معماری و استقرار، نتایج آزمون، خروجی مجاز فقط‌خواندنی و فرم سامانه یا تصویر فیلدهای آن هم می‌توانند به بررسی کمک کنند.

## خروجی اسکیل‌ست

۱. **پیشنهاد گروه و ردیف محصول.** Agent فهرست و معیارهای رسمی را بررسی می‌کند و عنوان، کد ردیف، مرجع و دلیل انطباق محصول را می‌گوید.

۲. **بررسی منابع پروژه.** ریپوها، لندینگ‌ها و بقیهٔ منابع را می‌خواند تا ماژول‌ها و سازوکار فرایندهای اصلی را بشناسد و پیشنهاد ردیف را با شواهد تطبیق دهد.

۳. **پیشنهاد ساختار مستندات.** مشخص می‌کند چه PDFهایی لازم است، هرکدام چه بخش‌هایی دارد، کدام شواهد و دیاگرام‌ها در آن می‌آیند و به کدام فیلد فرم مربوط است.

۴. **ساخت PDF و بعد نوشتن متن فرم.** PDFها را تولید و بازبینی می‌کند، سپس متن هر فیلد را آمادهٔ کپی می‌نویسد و نام دقیق PDF پیوست را کنار آن می‌گذارد.

## اسکیل‌ها و فرمان‌ها

| اسکیل | Claude Code، OpenCode و Gemini CLI | Codex |
|---|---|---|
| [راهبر پرونده](.agents/skills/daneshbonyan/SKILL.md) | `/setup` از شناخت پروژه تا پیشنهاد گروه و ساختار PDF، یا `/daneshbonyan` برای کل فرایند | `$daneshbonyan` |
| [انتخاب گروه و ردیف](.agents/skills/daneshbonyan-criteria/SKILL.md) | `/daneshbonyan-criteria` | `$daneshbonyan-criteria` |
| [بررسی منابع و شواهد](.agents/skills/daneshbonyan-evidence/SKILL.md) | `/daneshbonyan-evidence` | `$daneshbonyan-evidence` |
| [مصاحبه](.agents/skills/daneshbonyan-interview/SKILL.md) | `/daneshbonyan-interview` | `$daneshbonyan-interview` |
| [ساخت PDF و متن فرم](.agents/skills/daneshbonyan-documents/SKILL.md) | `/daneshbonyan-documents`، یا `/daneshbonyan-review` برای بازبینی فایل‌های موجود | `$daneshbonyan-documents` |

برای اجرای بخشی از کار، فایل، لینک یا محدودهٔ مورد نظر را بعد از نام فرمان بنویسید.

## مسیر کشف در Agentها

محتوای مشترک اسکیل‌ها در `.agents/skills/<name>/SKILL.md` است. در این مخزن، فایل‌های فرمان همان اسکیل‌ها را می‌خوانند و پنج اسکیل بومی Claude Code از `.claude/skills/` با پیوند نسبی به همان پوشه‌ها می‌رسند.

| Agent | اسکیل و فرمان در این مخزن |
|---|---|
| Codex | اسکیل‌های `.agents/skills/` با `$<name>` یا منوی `/skills`. [مستندات Codex](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) |
| Claude Code | پنج اسکیل بومی در `.claude/skills/` برای کشف خودکار و اجرا با `/`، به همراه فرمان‌های `.claude/commands/` از جمله فرمان بازبینی. [مستندات Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load) |
| OpenCode | کشف اسکیل از `.agents/skills/` و فرمان‌ها از `.opencode/commands/`. [اسکیل‌ها](https://opencode.ai/docs/skills/) · [فرمان‌ها](https://opencode.ai/docs/commands/) |
| Gemini CLI | کشف اسکیل از `.agents/skills/` و فرمان‌های TOML از `.gemini/commands/`. [اسکیل‌ها](https://geminicli.com/docs/cli/skills/) · [فرمان‌ها](https://geminicli.com/docs/cli/custom-commands/) |
| GitHub Copilot در VS Code | پوشه‌های کامل اسکیل را در `.github/skills/` پروژه قرار دهید. کشف و فراخوانی به Harness منتخب وابسته است. [مرجع Agent Skills در VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |
| سایر میزبان‌های Agent Skills | پنج پوشهٔ کامل اسکیل را با `assets/` و فایل‌های همراهشان، از جمله `references/`، کنار یکدیگر در مسیر اسکیل میزبان قرار دهید. [استاندارد Agent Skills](https://agentskills.io/specification) |

### نصب اسکیل‌ها در پروژه‌ای دیگر

پس از انتشار نسخهٔ مخزن، از ریشهٔ پروژهٔ مقصد این فرمان را اجرا کنید و Agent خود را انتخاب کنید. هر پنج اسکیل را با هم نصب کنید تا راهبر به اسکیل‌های تخصصی دسترسی داشته باشد. [راهنمای نصب Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```bash
npx skills add imamirezaei/Donesh-Bonyan-Documentation --skill '*'
```

این فرمان پوشه‌های اسکیل و قالب‌های همراهشان را نصب می‌کند. برای فرمان‌های بومی `/` از فایل‌های همین مخزن استفاده کنید.

اگر فرمان‌های این مخزن را به پروژهٔ دیگری می‌برید، `.agents/skills/` و پوشهٔ فرمان Agent را با همان مسیر نسبی کپی کنید. برای استفاده از اسکیل‌های بومی Claude Code در محیطی که Git پیوندهای نمادین را فعال نکرده، می‌توانید پنج پوشهٔ کامل اسکیل را در `.claude/skills/` پروژهٔ مقصد کپی کنید یا از گزینهٔ `--agent claude-code --copy` در فرمان نصب استفاده کنید.

## قالب‌ها و راهنمای PDF

- [شناخت پروژه و منابع](.agents/skills/daneshbonyan/assets/project-intake.md)
- [ماتریس گروه، ردیف و معیار](.agents/skills/daneshbonyan-criteria/assets/criteria-matrix.md)
- [نمایهٔ ادعا، شواهد و شاخص‌های عملیاتی](.agents/skills/daneshbonyan-evidence/assets/evidence-register.md)
- [مصاحبه و شکاف شواهد](.agents/skills/daneshbonyan-interview/assets/interview-log.md)
- [متن فرم و نام PDF هر فیلد](.agents/skills/daneshbonyan-documents/assets/form-fields.md)
- [طرح پیوست فنی](.agents/skills/daneshbonyan-documents/assets/technical-dossier.md)
- [راهنمای ساخت و بازبینی PDF](.agents/skills/daneshbonyan-documents/references/render-pdf.md)
- [چک‌لیست بازبینی و تحویل](.agents/skills/daneshbonyan-documents/assets/release-checklist.md)

## منابع PDF ارزیابی دانش‌بنیان

چهار PDF زیر همراه اسکیل «انتخاب گروه و ردیف» نصب می‌شوند. اسکیل از مسیرهای نسبی به مدارک دسترسی دارد و در [راهنمای منابع](.agents/skills/daneshbonyan-criteria/references/README.md) روش انتخاب، خواندن و ارجاع به هر مدرک توضیح داده شده است.

- [فهرست کالا و خدمات دانش‌بنیان، ویرایش نهم، زمستان ۱۴۰۴](.agents/skills/daneshbonyan-criteria/references/knowledge-based-goods-services-catalogue-ed9-winter-1404.pdf)
- [معیارهای تفصیلی ارزیابی](.agents/skills/daneshbonyan-criteria/references/detailed-assessment-criteria.pdf)
- [معیارهای حوزهٔ فناوری اطلاعات، ارتباطات رایانه‌ای و نرم‌افزار](.agents/skills/daneshbonyan-criteria/references/ict-software-assessment-criteria.pdf)
- [مستندات قانونی و آیین‌نامه‌های دانش‌بنیان](.agents/skills/daneshbonyan-criteria/references/legal-documents-and-regulations.pdf)

این فایل‌ها نسخه‌های مرجع ذخیره‌شده‌اند. برای تصمیم پرونده، تاریخ و نسخهٔ قابل اعمال را با مرجع رسمی و فرم جاری تطبیق دهید.

## طراحی نمودار

برای ترسیم نمای سامانه، نمودار توالی، نمودار وضعیت و مسیرهای چندنقشی می‌توانید **Diagram Design** را به Agent خود اضافه کنید. انتخاب قالب نمودار را به سؤال همان بخش پیوند بدهید و خوانایی برچسب‌ها را در خروجی A4 بررسی کنید. [ریپوی Diagram Design و راهنمای نصب هر Agent](https://github.com/cathrynlavery/diagram-design#install)

یکی از روش‌های نصب اختیاری که در پروژهٔ Diagram Design معرفی شده است:

```bash
npx skills add cathrynlavery/diagram-design
```

## استفاده از پروندهٔ واقعی

قالب‌ها را در فضای کاری مجاز تیم تکمیل کنید. دادهٔ ورود، اطلاعات مشتری و اسناد پروندهٔ واقعی را خارج از مخزن عمومی قالب‌ها نگه دارید. ردیف‌ها و مدارک الزامی را در هر پرونده با آخرین نسخهٔ مرجع رسمی و فرم جاری تطبیق دهید.
