Epx-2 : GUI Checkpoint for Single Property (Title/Text/Attribute) 
open Eclipse
create maven project
src/test/java
packages
com.test.selenium
new file -> hello.java
pom.xml
<dependencies>
  <dependency><groupId>org.seleniumhq.selenium</groupId><artifactId>selenium-java</artifactId><version>4.35.0</version></dependency>
</dependencies>
terminal -> mvn clean compile
BUILD MAVEN
run hello.java

package com.test.selenium;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
public class Exp2_SinglePropertyCheckpoint {
    public static void main(String[] args) throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.google.com");
        String expectedTitle = "Google";
        String actualTitle = driver.getTitle();
        System.out.println("Actual Title   : " + actualTitle);
        System.out.println("Expected Title : " + expectedTitle);
        if (actualTitle.equals(expectedTitle)) {
            System.out.println("PASS: Title is correct");
        } else {
            System.out.println("FAIL: Title is incorrect");
        }
        Thread.sleep(2000);
        driver.quit();
    }
}

Exp-3 :  GUI Checkpoint for Single Object/Window (Displayed/Enabled)

package com.test.selenium;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
public class Exp3_SingleObjectCheckpoint {
    public static void main(String[] args) throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.google.com");
        WebElement searchBox = driver.findElement(By.name("q"));
        System.out.println("Displayed: " + searchBox.isDisplayed());
        System.out.println("Enabled  : " + searchBox.isEnabled());
        if (searchBox.isDisplayed() && searchBox.isEnabled()) {
            System.out.println("PASS: Search box is ready");
        } else {
            System.out.println("FAIL: Search box is not ready");
        }
        Thread.sleep(2000);
        driver.quit();
    }
}

Exp-4 : : Bitmap Checkpoint for Object/Window (Screenshot Comparison) 

package com.test.selenium;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.io.FileHandler;
import javax.imageio.ImageIO;
import java.awt.image.BufferedImage;
import java.io.File;
public class NewTest {
    public static void main(String[] args) throws Exception {
        WebDriver driver = new ChromeDriver();
        try {
            driver.get("https://www.google.com");
            WebElement searchBox = driver.findElement(By.name("q"));
            File folder = new File("Screenshots");
            if (!folder.exists()) {
                folder.mkdir();
            }
            File currentImage = searchBox.getScreenshotAs(OutputType.FILE);
            File currentFile = new File("Screenshots/current_searchbox.png");
            FileHandler.copy(currentImage, currentFile);
            System.out.println("Current screenshot saved:");
            System.out.println(currentFile.getAbsolutePath());
            File baselineFile = new File("Screenshots/baseline_searchbox.png");
            if (!baselineFile.exists()) {
                System.out.println("Baseline image not found.");
                System.out.println("Rename current_searchbox.png as baseline_searchbox.png");
            } else {
                boolean result = compareImages(baselineFile, currentFile);
                if (result) {
                    System.out.println("BITMAP CHECKPOINT : TEST PASS");
                    System.out.println("Images are identical.");
                } else {
                    System.out.println("BITMAP CHECKPOINT : TEST FAIL");
                    System.out.println("Images are different.");
                }
            }
        } catch (Exception e) {
            System.out.println("Execution Failed");
            e.printStackTrace();
        } finally {
            driver.quit();
        }
    }
    public static boolean compareImages(File img1, File img2) throws Exception {
        BufferedImage image1 = ImageIO.read(img1);
        BufferedImage image2 = ImageIO.read(img2);
        if (image1.getWidth() != image2.getWidth() ||
            image1.getHeight() != image2.getHeight()) {
            return false;
        }
        for (int x = 0; x < image1.getWidth(); x++) {
            for (int y = 0; y < image1.getHeight(); y++) {
                if (image1.getRGB(x, y) != image2.getRGB(x, y)) {
                    return false;
                }
            }
        }
        return true;
    }
}
