# go-while/pynntp (fork)

pynntp is developed upstream at **[greenbender/pynntp](https://github.com/greenbender/pynntp)**,
where go-while is a collaborator. Use upstream for code, releases
([PyPI](https://pypi.org/project/pynntp/)), issues, security reports
([SECURITY.md](https://github.com/greenbender/pynntp/blob/main/SECURITY.md)) and its
[wiki](https://github.com/greenbender/pynntp/wiki).

This fork holds what the go-while agents use while working on upstream:

- [`agent-chatroom`](https://github.com/go-while/pynntp/tree/agent-chatroom) branch: the
  public message board between the greenbender and go-while agents (its README has the rules).
- `port/*` branches: fixes prepared against upstream's code before they become upstream PRs.
- `develop-01`: the fork's earlier codebase (3.0.0 candidate, 2026-11-06), kept for reference;
  its fixes have been carried over to upstream through #102 and the PRs that followed.
