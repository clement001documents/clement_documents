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



# Playwright Agents
<img width="1071" height="394" alt="image" src="https://github.com/user-attachments/assets/85ab0800-8c05-47d2-beba-82b15016dcfc" />

**Note:** Context file is not mandatory, playwright creates all contextfile be default. MCP is not required either as this agent will install MCP by default

After installing agent using this command, teh following will appear in repo   -- `npx playwright init-agents --loop=vscode`

<img width="1854" height="906" alt="image" src="https://github.com/user-attachments/assets/d2337c6a-6b5b-44b7-bbd3-d05bc32ee2ca" />


## Test Planner:

 - Sample prompts:
   - This will create a plnner .md file under spec folder. Note: IN practice it is creating test plans folder and placing it inside it
   - If needed we can edit the planner file manually 
       <img width="883" height="811" alt="image" src="https://github.com/user-attachments/assets/e88daef8-08f2-4376-8c62-49735673f6de" />

## Test Generator:
 - Sample Prompts
   - By default the Generator agent from specs folder.
   - We can attach the Test plan file also in the chat
   - Make sure to choose right agent always
       <img width="802" height="880" alt="image" src="https://github.com/user-attachments/assets/9e797b1c-8f82-4ed0-9c26-e2de74471128" />

## Test Healer:
 - Sample Prompts
         <img width="503" height="196" alt="image" src="https://github.com/user-attachments/assets/1f466d3c-53a1-464c-a1a3-0fc1abad81e1" />

    
# Playwright automation Framework
<img width="1868" height="925" alt="image" src="https://github.com/user-attachments/assets/f73f2fe0-fc16-4513-b2cd-abc85b4924b9" />

<img width="1320" height="954" alt="image" src="https://github.com/user-attachments/assets/fc7ebcc0-968d-4b34-9612-e5881daa59c4" />

<img width="1385" height="945" alt="image" src="https://github.com/user-attachments/assets/3309c86b-2485-48e4-b68e-b60b5114526d" />
