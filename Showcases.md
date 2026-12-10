Well-known diagrams, redrawn in Tafel. Each one shows a different kind of diagram the canvas handles.

Every diagram is an ordinary Tafel board. To open one yourself, download its board file (on GitHub: **Download raw file**), then use **Import** in Tafel.

See also [[Features]] for the building blocks and [[Templates]] for the workshop boards that come with Tafel.

## TCP connection states

![TCP connection states in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/01-tcp-state-machine.jpg)

A state machine: the twelve states of a TCP connection from RFC 793 as ellipses, transitions with multi-line labels, rounded connectors that route around everything else.

Board file: [01-tcp-state-machine.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/01-tcp-state-machine.tafel.json)

## OAuth 2.0 authorization code flow

![OAuth 2.0 authorization code flow in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/05-oauth2-auth-code.jpg)

A sequence diagram: lifelines and messages in both directions, with long URLs and JSON as message labels.

Board file: [05-oauth2-auth-code.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/05-oauth2-auth-code.tafel.json)

## BPMN: ordering a pizza

![BPMN: ordering a pizza in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/07-bpmn-pizza.jpg)

A business process: pools and lanes as nested frames, gateways as diamonds, events as small circles, message flows crossing between the pools.

Board file: [07-bpmn-pizza.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/07-bpmn-pizza.tafel.json)

## Git branching model

![Git branching model in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/09-git-flow.jpg)

A timeline: branches as lanes, commits as small circles, merges as diagonal arrows, release tags as tiny sticky notes.

Board file: [09-git-flow.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/09-git-flow.tafel.json)

## Venn diagrams

![Venn diagrams in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/venn-diagrams.jpg)

Overlapping see-through circles: three for desirable, feasible and viable, four for ikigai. Labels sit in each region of the overlap.

Board file: [venn-diagrams.tafel.json](https://raw.githubusercontent.com/wiki/itst/tafel/boards/venn-diagrams.tafel.json)

## Periodic table of the elements

![Periodic table of the elements in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/16-periodic-table.jpg)

A dense grid: all 118 elements as small boxes, each label fitted to its cell, including the lanthanide and actinide rows.

Board file: [16-periodic-table.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/16-periodic-table.tafel.json)

## Kubernetes components

![Kubernetes components in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/19-kubernetes-components.jpg)

An architecture diagram: frames nested four levels deep (cluster, node, pod, containers) with connectors between them.

Board file: [19-kubernetes-components.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/19-kubernetes-components.tafel.json)

## Darwin's "I think" tree

![Darwin's "I think" tree in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/22-darwin-i-think.jpg)

A sketch: the famous tree from Darwin's Notebook B (1837), redrawn by hand with the pen tool.

Board file: [22-darwin-i-think.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/22-darwin-i-think.tafel.json)

## The United Nations in six languages

![The United Nations in six languages in Tafel](https://raw.githubusercontent.com/wiki/itst/tafel/images/showcase/25-un-six-languages.jpg)

An org chart in many scripts: the UN's principal organs labelled in Arabic, Chinese, English, French, Russian and Spanish, right-to-left and left-to-right side by side.

Board file: [25-un-six-languages.tafel.json](https://github.com/itst/tafel/blob/main/test/diagrams/boards/25-un-six-languages.tafel.json)

More boards, including the ones used to test Tafel's layout and routing, are in [`test/diagrams/boards`](https://github.com/itst/tafel/tree/main/test/diagrams/boards).
