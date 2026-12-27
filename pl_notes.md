textContent methods:

```
test("xpath verifications and textContent methods", async ({page})=>{
    await page.goto("https://demowebshop.tricentis.com/");
    const pageLogo:Locator = page.locator("xpath=//img[@alt='Tricentis Demo Web Shop']");
    await expect(pageLogo).toBeVisible();
    const computerProducts:Locator = page.locator("xpath=//h2/a[contains(@href,'computer')]");
    const productCount:number = await computerProducts.count();
    expect(productCount).toBeGreaterThan(0);
    expect(productCount).toEqual(4);
    /*
    Below code will throw an erro as "Error: Strict mode violation" because it is returning a string[] 
    array
    computerProducts.textCount();
    */
    console.log("First computer product:", await computerProducts.first().textContent());
    console.log("Last computer product:", await computerProducts.last().textContent());
    console.log("nth computer product:", await computerProducts.nth(2).textContent());
    const allText:string[] = await computerProducts.allTextContents();
    for (let productText of allText){
        console.log("productText:", productText);
    }

})

```

Normailize space - //*[normalize-space()='text goes here']  --> this will ignore space

. Instead of text() - //*[.='text goes here']  --> this is same as using text()




<img width="858" height="868" alt="image" src="https://github.com/user-attachments/assets/767602da-41c5-4ca2-93cd-e8f35824a2ca" />

<img width="525" height="295" alt="image" src="https://github.com/user-attachments/assets/83a78112-901a-49a4-aa8b-a057ebc6ddfa" />





---

Pavan git hub - 

**Agents**
<img width="1071" height="394" alt="image" src="https://github.com/user-attachments/assets/85ab0800-8c05-47d2-beba-82b15016dcfc" />

**Note:** Context file is not mandatory, playwright creates all contextfile be default. MCP is not required either as this agent will install MCP by default

After installing agent using this command, teh following will appear in repo   -- `npx playwright init-agents --loop=vscode`

<img width="1854" height="906" alt="image" src="https://github.com/user-attachments/assets/d2337c6a-6b5b-44b7-bbd3-d05bc32ee2ca" />






