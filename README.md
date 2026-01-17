# Agent Performance Skills

A set of performance best-practice skills for TypeScript, Go, and Rust, packaged for the add-skill CLI.

## Skills

- `typescript-performance-best-practices`
- `go-performance-best-practices`
- `rust-performance-best-practices`

## Install (add-skill)

List available skills:

```bash
npx add-skill <owner>/<repo> --list
```

Install specific skills (project scope):

```bash
npx add-skill <owner>/<repo> \
  --skill typescript-performance-best-practices \
  --skill go-performance-best-practices
```

Install globally and target specific agents:

```bash
npx add-skill <owner>/<repo> -g -a <agent>
```

Run `npx add-skill --help` to see current agent identifiers and options.

## Structure

Each skill lives under `skills/<skill-name>/` and includes a `SKILL.md` with YAML frontmatter.
