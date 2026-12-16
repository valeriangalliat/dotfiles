.PHONY: theme
theme:
	mkdir -p themes
	curl -fsSL --max-time 20 https://raw.githubusercontent.com/pingdotgg/t3code/main/packages/shared/src/themePalettes.ts \
		| sed -n '/const T3_CODE_DARK_THEME_COLORS/,/^};/p' \
		| jq -Rn '[inputs | capture("  (?<key>\\w+): \"(?<value>#[0-9a-fA-F]+)\"")] | from_entries' > themes/colors.tmp
	curl -fsSL --max-time 20 https://cdn.jsdelivr.net/npm/@pierre/highlights@latest/dist/themes/github-dark.js \
		| sed 's/^export default //; s/;$$//' \
		| jq '.style | .syntax + {foreground: {color: .["editor.foreground"]}}' > themes/syntax.tmp
	jq -se 'select((.[0] | length) >= 61 and .[1].keyword) | {version: 1, id: "t3-github-dark", name: "T3 Code · GitHub Dark", appearance: "dark", colors: .[0], syntax: {dark: .[1]}}' \
		themes/colors.tmp themes/syntax.tmp > themes/t3-github-dark.json.new
	mv themes/t3-github-dark.json.new themes/t3-github-dark.json
	rm themes/colors.tmp themes/syntax.tmp
