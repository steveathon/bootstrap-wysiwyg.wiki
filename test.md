`    public async Task<IActionResult> GetArticles()
    {
        ArticleService articleService = new ArticleService();
        List<Article> articles = await articleService.GetArticlesAsync();
        return Json(articles);
    }`