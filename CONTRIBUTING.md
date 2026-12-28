# How to submit your work

Nobody pushes directly to `main`. Work on your own branch and open a pull request. Karthikeyan reviews it before it is merged.

Use your own branch name in place of `indra`.

**First time**

```
git clone https://github.com/karthikeyan-shankar/train-traffic-control.git
cd train-traffic-control
git switch indra
```

**Each time you work**

```
git switch indra
git pull
git fetch origin
git merge origin/main
```

Make your changes in your own folder, then:

```
git add indra
git commit -m "Say what you changed"
git push
```

**When a piece is ready**

1. Open the repository on GitHub and choose **Pull requests**, then **New pull request**.
2. Set **base** to `main` and **compare** to your branch.
3. Fill in the form and create the pull request.
4. If changes are requested, push again to the same branch. The pull request updates itself.

Do not delete your branch after merging. Agree with the team before changing another member's folder or the shared data format.
