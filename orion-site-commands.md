# Orion site — commands

Скачай `orion-site-start.zip` з IT Step у `~/Downloads`, далі по черзі.

## 0
```bash
cd ~/Projects/claude/"it step" && unzip ~/Downloads/orion-site-start.zip && cd orion-site
git init -b main && git add . && git commit -m "Add initial site"
gh repo create orion-site --public --source=. --remote=origin --push
```

## 1
```bash
git switch -c add-crew-member
nano pages/crew.html
git diff && git add pages/crew.html && git diff --staged
git commit -m "Add crew member" && git push -u origin add-crew-member
gh pr create --base main --title "Add crew member" --body "added myself to crew.html, check the crew page"
git switch main && git switch -c update-mission-status
sed -i '/Оріон-1/s/триває/завершено/' pages/missions.html
git diff && git add pages/missions.html && git diff --staged
git commit -m "Update mission status" && git push -u origin update-mission-status
gh pr create --base main --title "Update mission status" --body "changed orion-1 status to finished in missions.html"
git switch main
```

## 2
```bash
gh pr review add-crew-member --comment -b "add a role after the name like in other rows"
git switch add-crew-member
nano pages/crew.html
git commit -am "Add crew member role" && git push
gh pr comment add-crew-member -b "done, added the role"
gh pr merge add-crew-member --merge && gh pr merge update-mission-status --merge
git switch main && git pull && git log --oneline --graph
```

## 3.1
```bash
R=repos/evgenevgenuk/orion-site/contents/README.md
gh api $R -q .content | base64 -d > /tmp/r.md && printf '\nСайт створено на навчальному курсі.\n' >> /tmp/r.md
gh api -X PUT $R -f message="Update README.md" -f sha="$(gh api $R -q .sha)" -f content="$(base64 -w0 /tmp/r.md)" > /dev/null
sed -i '0,/\.footer *{/s//&\n  font-size: 14px;/' styles.css
git commit -am "Update footer style"
git push
git pull --no-rebase --no-edit && git push
```

## 3.2
```bash
I=repos/evgenevgenuk/orion-site/contents/index.html
gh api $I -q .content | base64 -d | sed 's#<h1>.*</h1>#<h1>Станція Оріон: життя на орбіті</h1>#' > /tmp/i.html
gh api -X PUT $I -f message="Update index.html" -f sha="$(gh api $I -q .sha)" -f content="$(base64 -w0 /tmp/i.html)" > /dev/null
sed -i 's#<h1>.*</h1>#<h1>Оріон: наш дім на орбіті</h1>#' index.html
git commit -am "Update main title" && git push
git pull --no-rebase
nano index.html
grep -n '<<<<<<<\|=======\|>>>>>>>' index.html
git add index.html && git commit -m "Merge remote changes" && git push && git status
```

## 4.1
```bash
nano styles.css
git restore styles.css && git status
```

## 4.2
```bash
mkdir notes && echo "test" > notes/draft.txt
sed -i 's/Оріон, навчальний проєкт/Станція Оріон, навчальний проєкт/' index.html
git add index.html notes/draft.txt
git restore --staged notes/draft.txt && git status
git commit -m "Update footer text" && git push
```

## 4.3
```bash
sed -i 's#\.\./index\.html#../indx.html#' pages/missions.html
git commit -am "Add missions link" && git push
git switch -c fix-home-link
sed -i 's#\.\./indx\.html#../index.html#' pages/missions.html
git commit -am "Fix home link" && git push -u origin fix-home-link
gh pr create --base main --title "Fix home link" --body "fixed home link in missions.html"
gh pr merge fix-home-link --merge && git switch main && git pull
```

## 4.4
```bash
gh api -X POST repos/evgenevgenuk/orion-site/pages -f 'source[branch]=main' -f 'source[path]=/'
```

## 4.5
```bash
git switch -c finish-project
echo "notes/" > .gitignore
printf '\n## Сайт\n\nhttps://evgenevgenuk.github.io/orion-site/\n' >> README.md
git add .gitignore README.md && git commit -m "Add gitignore and site link"
git push -u origin finish-project
gh pr create --base main --title "Add gitignore and site link" --body "added gitignore for notes and site link to readme"
gh pr merge finish-project --merge && git switch main && git pull && git status
```

## Здати
- https://github.com/evgenevgenuk/orion-site
- https://github.com/evgenevgenuk/orion-site/pulls?q=is%3Apr+is%3Amerged
- https://evgenevgenuk.github.io/orion-site/
