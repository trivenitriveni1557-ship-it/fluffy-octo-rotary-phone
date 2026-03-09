import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

import java.util.List;

public class AppStorePractices {
    public static void main(String []args){
        System.setProperty("WebDriver.driver.Chrome","C:\\Testing tools\\ChromeSetup.exe");
        WebDriver driver = new ChromeDriver();
        driver.get("https://qaappstore.ccbp.tech");

        WebElement social = driver.findElement(By.xpath("//button[text()='Social']"));
        social.click();

        List<WebElement> socialitems = driver.findElements(By.className("app-item"));

        int count = socialitems.size();
        if( count == 10){
            System.out.println("Social apps count is correct");
        }else{
            System.out.println("Social apps count is incorrect");
        }


        //Click on the "Games" tab - use text() function.

        WebElement games = driver.findElement(By.xpath("//button[text()='Games']"));
        games.click();

        List<WebElement> gameslitems = driver.findElements(By.className("app-item"));

        int count1 = gameslitems.size();
        if( count1 == 10){
            System.out.println("Gaming apps count is correct");
        }else{
            System.out.println("Gaming apps count is incorrect");
        }
        // Click on the "News" tab - use text() function.
        WebElement news = driver.findElement(By.xpath("//button[text()='News']"));
        news.click();

        List<WebElement> newsitems = driver.findElements(By.className("app-item"));

        int cout2 = newsitems.size();

        if(cout2 ==10){
            System.out.println("News apps count is correct");
        }
        else {
            System.out.println("\"News apps count is incorrect");
        }

        //Test the search functionality
        news.click();

        WebElement find  = driver.findElement(By.className("search-input"));
        find.sendKeys("News");

        List<WebElement> itemnews = driver.findElements(By.className("app-item"));

        int count3 = itemnews.size();
        if(count3 ==7){
            System.out.println("News apps count is correct");
        }else{
            System.out.println("News apps count is incorrect");
        }

        List<WebElement> apps = driver.findElements(By.className("app-name"));
        boolean allContainNews = true;

        for(WebElement app : apps){
            String name = app.getText();

            if(!name.contains("News")){
                allContainNews = false;
                break;


            }
        }
        System.out.println("News");
        driver.close();


    }


}
