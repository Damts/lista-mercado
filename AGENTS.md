# Agent instructions — lista-mercado

- This code checkout has no Docker Compose development stack. Use the project's native Composer/PHP/Laravel and Flutter toolchains plus CI for routine development and tests.
- Do not create one-off containers or a Compose stack per task/branch. Do not run Compose or `docker run` from a worktree/copy. If a dev container becomes necessary, get explicit approval and establish one persistent canonical stack, not a new stack per adjustment.
- `/srv/apps/lista-mercado` is the server runtime/homologation deployment, not a dev/test environment. Never use it to test feature branches or deploy a task branch implicitly. Deploy only through the approved `deploy.sh` workflow in its canonical server directory.
- If source changes live in an unmounted worktree, validate with CI; do not claim the server containers tested that worktree.
