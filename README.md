# GitHub Pages Blog Documentation

## Setting Up Your GitHub Pages Blog

1. **Create a GitHub Repository:**  Start by creating a new repository on GitHub with the naming convention `username.github.io`, where `username` is your GitHub username.

2. **Enable GitHub Pages:** Go to the repository settings, scroll down to the "GitHub Pages" section, and select the branch you want to use (usually `main` or `master`).

3. **Choose a Theme:** You can choose a theme for your blog. GitHub offers several built-in themes for Jekyll.

4. **Create an Index File:** Add an `index.md` or `index.html` file that serves as the homepage for your blog.

## Writing Posts

1. **Create a New Post:** Create a directory called `_posts` in your repository.

2. **Post Naming Convention:** New posts should be named using the following convention: `YEAR-MONTH-DAY-title.md`. For example, `2026-03-03-my-first-post.md`.

3. **Post Front Matter:** Each post should begin with front matter to specify layout and title:
   
   ```yaml
   ---
   layout: post
   title: "My First Post"
   date: 2026-03-03
   ---
   ```

4. **Content:** Below the front matter, write your blog post in Markdown format.

## Customization Tips

- **Styling:** You can customize your blog's appearance by modifying the CSS files in your repository. You can add your own styles by creating a `style.css` file.

- **Plugins:** GitHub Pages supports a limited set of plugins. Look for supported plugins in the [GitHub Pages documentation](https://docs.github.com/en/pages/setting-up-a-custom-jekyll-theme).

- **Menu Navigation:** To add navigation links to your blog, you can create a `_config.yml` file and specify the menu items there.

## Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)