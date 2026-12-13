<div align="center">

# Git Merge Conflict Lab

**One file. Two edits. One manual resolution.**

[Open conflict.txt](conflict.txt) · [Start the exercise](#create-a-conflict) · [Resolve it](#resolve-and-verify)

</div>

```mermaid
gitGraph
    commit id: "Starting file"
    branch lab-feature
    commit id: "Feature wording"
    checkout main
    commit id: "Main wording"
    merge lab-feature id: "Resolved wording"
```

## Create a conflict

Use a **fresh practice clone** in Git Bash or a Unix shell. This exercise replaces the contents of [conflict.txt](conflict.txt) in that clone. All commits stay local.

```sh
git clone https://github.com/itzmeRubinaM/merge-conflict-demo.git merge-practice
cd merge-practice
git switch -c lab-feature
echo "Welcome from the feature branch" > conflict.txt
git add conflict.txt
git commit -m "Write the feature greeting"

git switch main
echo "Welcome from main" > conflict.txt
git add conflict.txt
git commit -m "Write the main greeting"
git merge lab-feature
```

The merge should pause because both branches replaced the same line. Run `git status` and open `conflict.txt`.

| Marker | Meaning |
| --- | --- |
| `<<<<<<< HEAD` | Your current branch starts here |
| `=======` | The two versions meet here |
| `>>>>>>> lab-feature` | The incoming branch ends here |

## Resolve and verify

Replace the marked block with a greeting that keeps the meaning you want. Save the file without the markers.

```sh
git add conflict.txt
git diff --cached --check
git commit -m "Combine the two greetings"
git log --graph --oneline --all
git status
```

Look for a merge commit with two parents and a clean working tree. To abandon the exercise while the conflict is still open, run `git merge --abort`.
