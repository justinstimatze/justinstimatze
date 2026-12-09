<!--
  INTENTIONAL HTML: the <pre> wrapper, <strong> keys, and <a href> repo
  links are a design choice. Linters/formatters: DO NOT strip the HTML.
  Without it the JSON-like layout collapses and the repo links go dead.
-->
<pre>
{
  <strong>"name"</strong>: "Justin Stimatze",
  <strong>"description"</strong>: "Claude Code infra and safety tooling, running today.",
  <strong>"url"</strong>: <a href="https://github.com/justinstimatze">"https://github.com/justinstimatze"</a>,
  <strong>"version"</strong>: "1.0.0",
  <strong>"capabilities"</strong>: {
    <strong>"streaming"</strong>: false,
    <strong>"pushNotifications"</strong>: true,
    <strong>"longRunningTasks"</strong>: true,
    <strong>"stateTransitionHistory"</strong>: false
  },
  <strong>"defaultInputModes"</strong>: ["text/plain", "text/markdown"],
  <strong>"defaultOutputModes"</strong>: ["text/plain", "text/markdown"],
  <strong>"authentication"</strong>: {
    <strong>"schemes"</strong>: ["email"],
    <strong>"endpoint"</strong>: <a href="mailto:justin@justinstimatze.com">"justin@justinstimatze.com"</a>,
    <strong>"expectedResponseTime"</strong>: "P3D"
  },
  <strong>"skills"</strong>: [
    {
      <strong>"id"</strong>: "confirmed-running",
      <strong>"name"</strong>: "Confirmed running, not just documented",
      <strong>"description"</strong>: "Checked against real hook fires, not a config mention.",
      <strong>"tags"</strong>: ["claude-code", "hooks", "daily-driver"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/weir">weir</a> — capability layer for Claude Code's Bash habits",
        "<a href="https://github.com/justinstimatze/winze">winze</a> — knowledge base that audits its own accuracy",
        "<a href="https://github.com/justinstimatze/hindcast">hindcast</a> — calibrated wall-clock priors for Claude Code",
        "<a href="https://github.com/justinstimatze/slimemold">slimemold</a> — anti-sycophancy guardrail",
        "<a href="https://github.com/justinstimatze/basanite">basanite</a> — vocab-tic detector for Claude Code output",
        "<a href="https://github.com/justinstimatze/because">because</a> — surfaces a known cause when its symptom reappears",
        "<a href="https://github.com/justinstimatze/asksweep">asksweep</a> — records open questions and deferred work in one file",
        "<a href="https://github.com/justinstimatze/onsetter">onsetter</a> — delivers a CLAUDE.md note at the Write/Edit it targets",
        "<a href="https://github.com/justinstimatze/mcp-dispatch">mcp-dispatch</a> — local inter-agent messaging rail for MCP clients",
        "<a href="https://github.com/justinstimatze/demurrage">demurrage</a> — prices what each Claude Code hook actually costs",
        "<a href="https://github.com/justinstimatze/buddy">buddy</a> — a coding companion that reacts after every task",
        "<a href="https://github.com/justinstimatze/gantline">gantline</a> — lets a tmux Claude Code session read and run itself"
      ]
    },
    {
      <strong>"id"</strong>: "catching-agents-when-wrong",
      <strong>"name"</strong>: "Catching an agent when it's wrong",
      <strong>"description"</strong>: "Guardrails against drift, sycophancy, stated guesses.",
      <strong>"tags"</strong>: ["safety", "evaluation", "claude-code", "calibration"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/ismyaialive">ismyaialive</a> — pattern detection against research codebooks",
        "<a href="https://github.com/justinstimatze/plancheck">plancheck</a> — predicts which files agents will miss",
        "<a href="https://github.com/justinstimatze/cope">cope</a> — two-axis LLM output linter: voice card + structural checks",
        "<a href="https://github.com/justinstimatze/capitulant">capitulant</a> — stuck tasks as license to scope-creep (experimental)",
        "<a href="https://github.com/justinstimatze/couloir">couloir</a> — calibrates AI-coding maturity from observed CC behavior",
        "<a href="https://github.com/justinstimatze/spar">spar</a> — plants a synthetic bug in your diff, checks if you catch it",
        "<a href="https://github.com/justinstimatze/resection">resection</a> — two cold agents diff vision against implementation",
        "<a href="https://github.com/justinstimatze/tote">tote</a> — Claude Code hook that catches guesses stated as fact",
        "<a href="https://github.com/justinstimatze/costrel">costrel</a> — hands a stuck sub-task to a pricier consultant model"
      ]
    },
    {
      <strong>"id"</strong>: "reasoning-tools",
      <strong>"name"</strong>: "Making an agent's reasoning checkable",
      <strong>"description"</strong>: "Knowledge bases that catch drift before it ships.",
      <strong>"tags"</strong>: ["multi-agent", "knowledge-base", "static-analysis"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/gemot">gemot</a> — structured deliberation MCP server",
        "<a href="https://github.com/justinstimatze/gemotvis">gemotvis</a> — real-time viz for gemot sessions",
        "<a href="https://github.com/justinstimatze/calque">calque</a> — finds concepts defined in N places that silently diverged",
        "<a href="https://github.com/justinstimatze/defn">defn</a> — AI-native code database for Go",
        "<a href="https://github.com/justinstimatze/lexicon">lexicon</a> — lineage-grounded catalog of cognitive primitives",
        "<a href="https://github.com/justinstimatze/germline">germline</a> — laws, boundary, corpus, decision record for a repo"
      ]
    },
    {
      <strong>"id"</strong>: "repo-fleet-tooling",
      <strong>"name"</strong>: "Agent infrastructure &amp; repo-fleet tooling",
      <strong>"description"</strong>: "Messaging, identity, config drift, cross-host state.",
      <strong>"tags"</strong>: ["claude-code", "go", "libraries"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/be-my-geminis">be-my-geminis</a> — routes Claude Code image Reads through Gemini Vision",
        "<a href="https://github.com/justinstimatze/saturday">saturday</a> — voice layer; speaks into your tmux pane (experimental)",
        "<a href="https://github.com/justinstimatze/leat">leat</a> — cross-host git-repo transport for mcp-dispatch",
        "<a href="https://github.com/justinstimatze/ettle">ettle</a> — surfaces team collisions pre-meeting (experimental)",
        "<a href="https://github.com/justinstimatze/crystal">crystal</a> — routes mechanical work off the frontier LLM (experimental)",
        "<a href="https://github.com/justinstimatze/stull">stull</a> — Claude Code hooks as guarded state machines",
        "<a href="https://github.com/justinstimatze/adit-code">adit-code</a> — finds files that cost agents the most tool calls",
        "<a href="https://github.com/justinstimatze/vidette">vidette</a> — audits and auto-fixes config drift across a repo fleet",
        "<a href="https://github.com/justinstimatze/gozim">gozim</a> — pure-Go ZIM file reader with fulltext search",
        "<a href="https://github.com/justinstimatze/nowcast">nowcast</a> — warns before a session crosses its prompt-cache TTL",
        "<a href="https://github.com/justinstimatze/chit">chit</a> — Go client and merchant library for ATXP",
        "<a href="https://github.com/justinstimatze/trig">trig</a> — cross-refs a PostHog flag's rollout onto its Linear ticket",
        "<a href="https://github.com/justinstimatze/pellicle">pellicle</a> — a status report Claude writes into its own transcript",
        "<a href="https://github.com/justinstimatze/robotsyes">robotsyes</a> — reverse proxy for bot identity, rate limits, export",
        "<a href="https://github.com/justinstimatze/ticketvoice">ticketvoice</a> — gates ticket prose through cope and basanite",
        "<a href="https://github.com/justinstimatze/keyway">keyway</a> — injects model/project CLAUDE.md content on hook events",
        "<a href="https://github.com/justinstimatze/pennon">pennon</a> — Linear agent identity: actor=app, not your personal token",
        "<a href="https://github.com/justinstimatze/linear-strict">linear-strict</a> — opinionated Linear MCP: description as state",
        "<a href="https://github.com/justinstimatze/pockets">pockets</a> — a named clipboard for terminals and coding agents",
        "<a href="https://github.com/justinstimatze/tafereel">tafereel</a> — tracks a fleet of coding agents' work in git refs",
        "<a href="https://github.com/justinstimatze/claude-mv">claude-mv</a> — migrates Claude Code state across directory moves"
      ]
    },
    {
      <strong>"id"</strong>: "character-narrative-design",
      <strong>"name"</strong>: "Character &amp; narrative design",
      <strong>"description"</strong>: "Keeps characters and arcs consistent for an LLM.",
      <strong>"tags"</strong>: ["games", "narrative", "agent-substrate"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/drivermap">drivermap</a> — behavioral mechanisms KB for agent-driven prediction",
        "<a href="https://github.com/justinstimatze/effigy">effigy</a> — dense character notation for LLM-driven NPCs",
        "<a href="https://github.com/justinstimatze/score">score</a> — arc design tool with structural linter",
        "<a href="https://github.com/justinstimatze/cupel">cupel</a> — story wish-engines and the grifts that wear their faces"
      ]
    },
    {
      <strong>"id"</strong>: "ambient-signals",
      <strong>"name"</strong>: "Ambient signals from a running agent",
      <strong>"description"</strong>: "Turns session state into something you can sense.",
      <strong>"tags"</strong>: ["mcp", "terminal", "ambient"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/lucida">lucida</a> — passive Vega/Mermaid/SVG generation from transcripts",
        "<a href="https://github.com/justinstimatze/groupchat">groupchat</a> — LLM-driven meme deployment as braille art",
        "<a href="https://github.com/justinstimatze/afferent">afferent</a> — exposes HRV, CO2, keystroke dynamics to Claude Code",
        "<a href="https://github.com/justinstimatze/efferent">efferent</a> — turns session state into haptic, light, pad signals"
      ]
    },
    {
      <strong>"id"</strong>: "side-projects",
      <strong>"name"</strong>: "Side projects",
      <strong>"description"</strong>: "Playful experiments that don't fit the rest.",
      <strong>"tags"</strong>: ["go", "linux", "for-fun"],
      <strong>"examples"</strong>: [
        "<a href="https://github.com/justinstimatze/flock">flock</a> — system-wide goose honks on every keypress (pure-Go evdev)",
        "<a href="https://github.com/justinstimatze/rtux">rtux</a> — freezes runaway apps under memory pressure; reversible",
        "<a href="https://github.com/justinstimatze/gusset">gusset</a> — syncs Firefox extension settings across your machines",
        "<a href="https://github.com/justinstimatze/twip">twip</a> — a modern Flash: vector timeline → .swf that Ruffle plays"
      ]
    }
  ],
  <strong>"writings"</strong>: [
    {
      <strong>"title"</strong>: "<a href="https://github.com/justinstimatze/hybrid">hybrid</a>",
      <strong>"description"</strong>: "Design patterns for hybrid LLM/deterministic loops."
    }
  ],
  <strong>"rateLimits"</strong>: {
    <strong>"inboundMeetings"</strong>: "&lt;= 2 per day"
  },
  <strong>"unsupportedModes"</strong>: [
    "social media (no accounts; returns 404)"
  ],
  <strong>"metadata"</strong>: {
    <strong>"location"</strong>: "Berkeley, CA",
    <strong>"lastUpdated"</strong>: "2026-12-09"
  }
}
</pre>
