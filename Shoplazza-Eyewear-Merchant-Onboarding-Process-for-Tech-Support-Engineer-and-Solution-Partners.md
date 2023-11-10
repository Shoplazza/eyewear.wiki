- **Store Establishing**
  - This process is usually done by AM, staying close with them in case they need any help.

- **Items Import**
  - **Import from Shopify**: Using our built-in import from Shopify feature or check with @Zidane Wu, their team has done this before and they have the script to migrate it.
    - However, there are always exceptions that may not work with the existing import script, for example: `https://drlenschange.com/products/reading-1-50-index-td2-super-tough-anti-scratch` this store created a different product in Shopify for one single type of lenses. In this case, you are required to design a custom flow with the merchant to help them build a store with a smooth purchase experience.
  - **Import from CSV/Excel that merchant provided**: In common cases, merchants are able to export their product info as CSV/Excel from a variety of sources. You need to format the CSV/Excel in the form of import templates available in our admin panel.
    ![image](https://github.com/Shoplazza/eyewear/assets/37362503/f429d4d9-7699-4ed0-9a94-c0749265cedd)
    - If the merchant provided multiple CSV/Excel because they are using different CMS/PMS to manage the product info, make sure there is a unique identifier that can associate the same item across the sheets.
    - If the merchant only has offline image assets, you can upload it to S3 (you have to apply for one if you don't have it already) or follow [How to make a mass amount of image assets accessible on the public internet](https://shoplazza.feishu.cn/docx/RGvadYdfPozPWwxdCHfc7DmMnhd) to host it on your own computer.
    - Also, check with the merchant what info or parameters need to be put in the description.
  - **Import from an existing website that the merchant owns**:
    - Ensure that the merchant owns the website; we don't want to get into any copyright issues with image assets and so on.
    - Start by web crawling the links for the products, usually found in the sitemap. If there are no sitemaps, a more manual method may be required to fetch the links.
    - Most websites will have variants on a product page, which means you might not be able to gather information by clicking the webpage to switch selected variant types. To webscrape data from these websites, a headless browser is recommended. Puppeteer is one I used https://pptr.dev/ that can simulate the clicks.
      - You may ask the merchant to turn off bot detection if we get blocked.
    - The goal for this step is to generate a Shoplazza importable product sheet or upload the product through API.

- **Theme Customization**
  - The theme customization will be based on the theme "Bright". When you start working on it, ensure you are working on the latest version.
  - You can follow the [Shoplazza Theme Development Starter Guide](https://shoplazza.feishu.cn/docx/RK05diUqzoRtJhxJ77Dc8xVknVc) to begin theme development.
    - Compared to tailwindcss, bootstrap, native CSS/SCSS is recommended as it can help to prevent excessive DOM size, but I am open to switching if we need to reduce the workload.
    - Try not to introduce complicated JS libraries as these usually affect SEO.
  - The [Eyewear Theme Customization Starter Guide](https://shoplazza.feishu.cn/docx/RVD5dAJKooKBzaxk4CPcZ7hmnZc?from=from_copylink) is also a good resource to understand the business better.
  - Our design team will deliver a Figma design to you like this and highlight which part needs customization: `https://www.figma.com/file/Re70z0Bge7ll1tuBcTcx6l/MUJOSH-%E4%B8%BB%E9%A2%98%E5%AE%9A%E5%88%B6?type=design&node-id=29-1685&mode=design&t=z6NcvPu80TuzTbeX-0`
  - Some merchants will require their product description or parameters in a nicer design like this:
    ![image](https://github.com/Shoplazza/eyewear/assets/37362503/49fd2b6b-9433-49fb-b00e-1297d0e1c1c9)
  - My recommendation is to generate the whole section in HTML at the time of importing the product excel sheet; it's a nice workaround as our excel import doesn't support metafields, and it's usually an excessive amount of work going through the OpenAPI to create metafields there and link the fields to products.
