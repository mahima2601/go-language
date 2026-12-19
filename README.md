# Learning Go: Beginner to Advanced

My plan for learning Go, aimed at platform/DevOps work (Kubernetes, Helm, cloud, CLI tools).

**Rule:** stick to one structured course, write code every day, and start a real project early. Don't jump between playlists.

---

## Quick start

- **YouTube:** freeCodeCamp Go course (free, long, builds 11 small projects)
- **Main resource:** [A Tour of Go](https://go.dev/tour), the official tutorial, runs in the browser
- **Reference:** [Go by Example](https://gobyexample.com)

Check that Go is installed:

```bash
go version
```

---

## Stage 1: Basics (weeks 1–3)

- [ ] Finish [A Tour of Go](https://go.dev/tour)
- [ ] Watch the freeCodeCamp Go course and type every example myself
- [ ] Use [Go by Example](https://gobyexample.com) as a quick reference

Topics:
- [ ] Variables, types, constants
- [ ] Functions
- [ ] Slices and maps
- [ ] Structs and methods
- [ ] Interfaces
- [ ] Error handling
- [ ] Packages and `go mod`

## Stage 2: Writing proper Go (weeks 3–6)

- [ ] [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) (free; teaches the language and testing together)
- [ ] Read [Effective Go](https://go.dev/doc/effective_go) (how Go code is normally written)

Topics:
- [ ] Goroutines
- [ ] Channels
- [ ] `sync` (Mutex, WaitGroup)
- [ ] `context`
- [ ] Testing (`go test`, table tests)
- [ ] Standard library: `net/http`, `os`, `encoding/json`

## Stage 3: Go for my job (weeks 6–12)

Courses (pick one):
- [ ] **Go for DevOps** (Packt book / [Educative](https://www.educative.io/courses/go-for-devops)): automation, cloud, Kubernetes API, Terraform, GitHub
- [ ] **[Essential Golang for DevOps](https://linuxhandbook.com/courses/golang/)** (Linux Handbook): beginner-friendly, builds real tools
- [ ] **[Golang for DevOps and Cloud Engineers](https://www.udemy.com/course/golang-for-devops-and-cloud-engineers)** (Udemy): Kubernetes Go client, AWS and Azure SDKs

Libraries to learn:
- [ ] `cobra` (CLI tools)
- [ ] `client-go` (Kubernetes)
- [ ] `net/http`
- [ ] `log/slog` (structured logging)

## Stage 4: Advanced (ongoing)

- [ ] Book: *Learning Go* by Jon Bodner
- [ ] Book: *100 Go Mistakes and How to Avoid Them*
- [ ] Read real Go code: `kubectl` and Helm source (both written in Go)
- [ ] Follow the [Go Blog](https://go.dev/blog) for new features

---

## YouTube channels by stage

| Stage | Channel |
|---|---|
| Beginner | freeCodeCamp (full course), Tech With Tim, TechWorld with Nana (good fit for DevOps people) |
| Intermediate | Boot.dev, Melkey |
| Advanced | Anthony GG (concurrency, building systems) |

> Check upload dates. Some popular Go videos are from 2019–2020, and parts of Go have changed since then (generics, modules).

---

## Practice project: `wrktalk` CLI

You learn fastest by building something you need. Start this in Stage 2 and keep adding to it.

Idea: a small CLI that runs my usual `kubectl` / `helm` checks against a namespace and prints a summary.

- [ ] v0: `wrktalk version` and `wrktalk hello` with `cobra`
- [ ] v1: `wrktalk pods -n <ns>`: list pods and their status with `client-go`
- [ ] v2: `wrktalk health -n <ns>`: show restarts, pending pods and failed jobs in one summary
- [ ] v3: `wrktalk releases`: list Helm releases and chart versions
- [ ] v4: tests, `--output json`, release binaries

---

## Timeline

Guides estimate **1–2 months** to learn the basics. It's faster if I build something real alongside the courses.

---

## Sources

- [freeCodeCamp – Best resources to learn Golang for free](https://www.freecodecamp.org/news/best-resources-to-learn-golang-for-free/)
- [freeCodeCamp – Golang tutorial list](https://www.freecodecamp.org/news/golang-tutorial-list-free-courses-learn-go-programming-language/)
- [Boot.dev – Best ways to learn Golang](https://www.boot.dev/blog/golang/best-ways-to-learn-golang)
- [Calhoun.io – Learning Go in 2025](https://calhoun.io/learning-go-in-2025)
- [Go Wiki – Learn](https://go.googlesource.com/wiki/+show/HEAD/Learn.md)
- [DEV – How to learn Go fast in 2026](https://dev.to/yash_sonawane25/how-to-learn-go-golang-fast-in-2026-complete-practical-roadmap-3eka)
- [DEV – 10 best places to learn Go in 2026](https://dev.to/stack_overflowed/10-best-places-to-learn-go-golang-in-2026-pnp)
- [Educative – How to become a Golang developer](https://www.educative.io/blog/how-to-become-a-golang-developer)
- [Learn with Path – Best Go YouTube channels 2026](https://learnwithpath.com/blog/best-youtube-channels-for-go-programming-2026)
- [Feedspot – Golang YouTubers](https://videos.feedspot.com/golang_youtube_channels/)
- [Go Forum – Video tutorials for golang](https://forum.golangbridge.org/t/video-tutorials-for-golang/26516)
- [O'Reilly – Go for DevOps](https://oreilly.com/library/view/go-for-devops/9781801818896)
- [Packt – Mastering Go for DevOps](https://www.packtpub.com/product/mastering-go-for-devops/9781837027323)
