# aneeshd98.github.io

This site holds a copy of **Field & Fiber**, at **https://aneeshd98.github.io/subthalamic-lab/**.
The main address is https://fieldandfiber.aneeshdeshpande.dev/, built from
[aneeshd98/field-and-fiber](https://github.com/aneeshd98/field-and-fiber).

Why a copy: some work networks open the custom domain only in an isolated browser, which forgets
progress after each session. This address opens normally there. It is also where the course used
to live, so progress saved here before the move is still here. Progress is kept separately at each
address.

- `subthalamic-lab/` is the built site. Don't edit it by hand. `.github/workflows/mirror.yml`
  rebuilds it from field-and-fiber's `main` every hour, and on demand (Actions → Mirror Field &
  Fiber → Run workflow). `subthalamic-lab/source-commit.txt` records which commit it was built from.
- `404.html` sends old course links (`/coding-practice/…` and missing pages under
  `/subthalamic-lab/`) to the copy, on this same site. Every other address goes to
  https://aneeshdeshpande.dev/.

Pages: Deploy from a branch, `main`, `/ (root)`. The repository must stay public.
Never create a repository named `subthalamic-lab`: GitHub Pages would serve it in place of this copy.
