default: start

s: start
start:
	claude

e: edit
edit:
	code -n .

u: update
update:
	@LATEST=$$(curl -fsSL https://downloads.claude.ai/claude-code-releases/latest) \
		|| { echo "error: failed to fetch latest version"; exit 1; }; \
	if grep -qF "$$LATEST" $$(which claude); then \
		echo "Already at latest ($$LATEST)"; \
	else \
		CURRENT=$$(readlink ~/.local/bin/claude | xargs basename); \
		echo "Updating from $$CURRENT to $$LATEST..."; \
		curl -fsSL https://claude.ai/install.sh | bash; \
	fi
