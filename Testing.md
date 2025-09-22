# Testing

Comprehensive testing guide for the PHP-SEO package, including unit tests, integration tests, and SEO validation testing.

## Overview

Testing is crucial for ensuring your SEO implementation works correctly and consistently. This guide covers testing strategies, tools, and best practices for validating SEO functionality with the PHP-SEO package.

## Testing Strategies

### Types of SEO Testing

1. **Unit Testing**: Test individual components and methods
2. **Integration Testing**: Test component interactions
3. **Functional Testing**: Test complete SEO workflows
4. **Validation Testing**: Verify SEO output correctness
5. **Performance Testing**: Ensure acceptable performance
6. **Regression Testing**: Prevent feature breakage

## Unit Testing

### Basic Test Setup

```php
use PHPUnit\Framework\TestCase;
use Rumenx\PhpSeo\SeoManager;
use Rumenx\PhpSeo\Config\SeoConfig;

class SeoManagerTest extends TestCase
{
    private SeoManager $seoManager;

    protected function setUp(): void
    {
        $config = new SeoConfig([
            'default_title' => 'Test Site',
            'default_description' => 'Test description'
        ]);
        
        $this->seoManager = new SeoManager($config);
    }

    public function testBasicAnalysis(): void
    {
        $html = '<html><head><title>Test Page</title></head><body><h1>Hello World</h1></body></html>';
        
        $analysis = $this->seoManager->analyze($html);
        
        $this->assertEquals('Test Page', $analysis->getTitle());
        $this->assertCount(1, $analysis->getHeadings()['h1']);
        $this->assertEquals('Hello World', $analysis->getHeadings()['h1'][0]);
    }

    public function testMetaTagGeneration(): void
    {
        $options = [
            'title' => 'Custom Title',
            'description' => 'Custom description',
            'keywords' => ['test', 'seo']
        ];

        $analysis = $this->seoManager->analyze('<html></html>', $options);
        $metaTags = $analysis->getMetaTags();

        $this->assertStringContainsString('Custom Title', $metaTags);
        $this->assertStringContainsString('Custom description', $metaTags);
        $this->assertStringContainsString('test, seo', $metaTags);
    }
}
```

### Testing Meta Tags

```php
class MetaTagsTest extends TestCase
{
    public function testTitleGeneration(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', ['title' => 'Test Title']);
        
        $metaTags = $analysis->getMetaTags();
        $this->assertStringContainsString('<title>Test Title</title>', $metaTags);
    }

    public function testDescriptionGeneration(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', [
            'description' => 'This is a test description'
        ]);
        
        $metaTags = $analysis->getMetaTags();
        $this->assertStringContainsString(
            '<meta name="description" content="This is a test description">',
            $metaTags
        );
    }

    public function testOpenGraphTags(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', [
            'title' => 'OG Test',
            'description' => 'OG Description',
            'image' => 'https://example.com/image.jpg',
            'url' => 'https://example.com/page'
        ]);
        
        $metaTags = $analysis->getMetaTags();
        
        $this->assertStringContainsString('<meta property="og:title" content="OG Test">', $metaTags);
        $this->assertStringContainsString('<meta property="og:description" content="OG Description">', $metaTags);
        $this->assertStringContainsString('<meta property="og:image" content="https://example.com/image.jpg">', $metaTags);
    }
}
```

### Testing Structured Data

```php
class StructuredDataTest extends TestCase
{
    public function testArticleSchema(): void
    {
        $seo = new SeoManager();
        $content = '<article><h1>Article Title</h1><p>Article content</p></article>';
        
        $analysis = $seo->analyze($content, [
            'type' => 'article',
            'title' => 'Article Title',
            'author' => 'John Doe',
            'published_at' => '2024-01-01T10:00:00Z'
        ]);
        
        $structuredData = $analysis->generateStructuredData();
        $schema = json_decode($structuredData, true);
        
        $this->assertEquals('Article', $schema['@type']);
        $this->assertEquals('Article Title', $schema['headline']);
        $this->assertEquals('John Doe', $schema['author']['name']);
    }

    public function testProductSchema(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', [
            'type' => 'product',
            'name' => 'Test Product',
            'price' => 29.99,
            'currency' => 'USD'
        ]);
        
        $structuredData = $analysis->generateStructuredData();
        $schema = json_decode($structuredData, true);
        
        $this->assertEquals('Product', $schema['@type']);
        $this->assertEquals('Test Product', $schema['name']);
        $this->assertEquals(29.99, $schema['offers']['price']);
    }
}
```

### Testing Content Analysis

```php
class ContentAnalysisTest extends TestCase
{
    public function testHeadingExtraction(): void
    {
        $html = '
            <html>
                <body>
                    <h1>Main Title</h1>
                    <h2>Subtitle 1</h2>
                    <h2>Subtitle 2</h2>
                    <h3>Sub-subtitle</h3>
                </body>
            </html>
        ';
        
        $seo = new SeoManager();
        $analysis = $seo->analyze($html);
        $headings = $analysis->getHeadings();
        
        $this->assertCount(1, $headings['h1']);
        $this->assertCount(2, $headings['h2']);
        $this->assertCount(1, $headings['h3']);
        $this->assertEquals('Main Title', $headings['h1'][0]);
    }

    public function testImageAnalysis(): void
    {
        $html = '
            <html>
                <body>
                    <img src="image1.jpg" alt="Image 1">
                    <img src="image2.jpg" alt="">
                    <img src="image3.jpg">
                </body>
            </html>
        ';
        
        $seo = new SeoManager();
        $analysis = $seo->analyze($html);
        $images = $analysis->getImages();
        
        $this->assertCount(3, $images);
        $this->assertEquals('Image 1', $images[0]['alt']);
        $this->assertEmpty($images[1]['alt']);
        $this->assertNull($images[2]['alt'] ?? null);
    }

    public function testKeywordDensity(): void
    {
        $html = '<html><body><p>SEO is important. SEO helps websites. Good SEO matters.</p></body></html>';
        
        $seo = new SeoManager();
        $analysis = $seo->analyze($html);
        $keywords = $analysis->getKeywordDensity();
        
        $this->assertArrayHasKey('seo', $keywords);
        $this->assertEquals(3, $keywords['seo']['count']);
    }
}
```

## Integration Testing

### Testing with Real Content

```php
class IntegrationTest extends TestCase
{
    public function testCompletePageAnalysis(): void
    {
        $html = file_get_contents(__DIR__ . '/fixtures/sample_page.html');
        
        $seo = new SeoManager();
        $analysis = $seo->analyze($html, [
            'url' => 'https://example.com/test-page',
            'type' => 'article'
        ]);
        
        // Test all components work together
        $this->assertNotEmpty($analysis->getTitle());
        $this->assertNotEmpty($analysis->getDescription());
        $this->assertNotEmpty($analysis->getMetaTags());
        $this->assertNotEmpty($analysis->generateStructuredData());
        
        // Test SEO recommendations
        $recommendations = $analysis->getRecommendations();
        $this->assertIsArray($recommendations);
    }

    public function testFrameworkIntegration(): void
    {
        // Test Laravel integration
        if (class_exists('Illuminate\Http\Request')) {
            $this->testLaravelIntegration();
        }
        
        // Test Symfony integration
        if (class_exists('Symfony\Component\HttpFoundation\Request')) {
            $this->testSymfonyIntegration();
        }
    }

    private function testLaravelIntegration(): void
    {
        $request = new \Illuminate\Http\Request();
        $request->merge(['content' => '<html><title>Laravel Test</title></html>']);
        
        $seo = app(SeoManager::class);
        $analysis = $seo->analyze($request->input('content'));
        
        $this->assertEquals('Laravel Test', $analysis->getTitle());
    }
}
```

### Testing Configuration

```php
class ConfigurationTest extends TestCase
{
    public function testDefaultConfiguration(): void
    {
        $config = new SeoConfig();
        $seo = new SeoManager($config);
        
        $this->assertInstanceOf(SeoManager::class, $seo);
        $this->assertNotNull($seo->getConfig());
    }

    public function testCustomConfiguration(): void
    {
        $customConfig = [
            'default_title' => 'Custom Site',
            'default_description' => 'Custom description',
            'meta_tags' => [
                'og:site_name' => 'Custom Site'
            ]
        ];
        
        $config = new SeoConfig($customConfig);
        $seo = new SeoManager($config);
        
        $analysis = $seo->analyze('<html></html>');
        $metaTags = $analysis->getMetaTags();
        
        $this->assertStringContainsString('Custom Site', $metaTags);
    }
}
```

## Functional Testing

### End-to-End SEO Testing

```php
class FunctionalSeoTest extends TestCase
{
    public function testCompleteWorkflow(): void
    {
        // Create content
        $content = $this->createTestContent();
        
        // Analyze content
        $seo = new SeoManager();
        $analysis = $seo->analyze($content, [
            'title' => 'Test Article',
            'description' => 'This is a test article for SEO',
            'type' => 'article',
            'author' => 'Test Author'
        ]);
        
        // Generate all SEO components
        $metaTags = $analysis->getMetaTags();
        $structuredData = $analysis->generateStructuredData();
        $recommendations = $analysis->getRecommendations();
        
        // Validate output
        $this->assertValidMetaTags($metaTags);
        $this->assertValidStructuredData($structuredData);
        $this->assertValidRecommendations($recommendations);
    }

    private function createTestContent(): string
    {
        return '
            <!DOCTYPE html>
            <html>
            <head>
                <title>Original Title</title>
            </head>
            <body>
                <h1>Main Heading</h1>
                <p>This is the main content of the article. It contains important information about SEO testing.</p>
                <h2>Subheading</h2>
                <p>More content here with additional information.</p>
                <img src="test-image.jpg" alt="Test Image">
            </body>
            </html>
        ';
    }

    private function assertValidMetaTags(string $metaTags): void
    {
        $this->assertStringContainsString('<title>', $metaTags);
        $this->assertStringContainsString('name="description"', $metaTags);
        $this->assertStringContainsString('property="og:', $metaTags);
    }

    private function assertValidStructuredData(string $structuredData): void
    {
        $schema = json_decode($structuredData, true);
        $this->assertNotNull($schema);
        $this->assertArrayHasKey('@context', $schema);
        $this->assertArrayHasKey('@type', $schema);
    }
}
```

## Validation Testing

### HTML Validation

```php
class ValidationTest extends TestCase
{
    public function testHtmlValidation(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', [
            'title' => 'Test & Title',
            'description' => 'Description with "quotes" and special chars'
        ]);
        
        $metaTags = $analysis->getMetaTags();
        
        // Test HTML entities are properly escaped
        $this->assertStringContainsString('Test &amp; Title', $metaTags);
        $this->assertStringContainsString('Description with &quot;quotes&quot;', $metaTags);
    }

    public function testSchemaValidation(): void
    {
        $seo = new SeoManager();
        $analysis = $seo->analyze('<html></html>', [
            'type' => 'article',
            'title' => 'Article Title',
            'published_at' => '2024-01-01T10:00:00Z'
        ]);
        
        $structuredData = $analysis->generateStructuredData();
        $schema = json_decode($structuredData, true);
        
        // Validate required Article properties
        $this->assertArrayHasKey('headline', $schema);
        $this->assertArrayHasKey('datePublished', $schema);
        $this->assertEquals('https://schema.org', $schema['@context']);
    }
}
```

### SEO Rules Testing

```php
class SeoRulesTest extends TestCase
{
    public function testTitleLength(): void
    {
        $seo = new SeoManager();
        
        // Test title too long
        $longTitle = str_repeat('A', 100);
        $analysis = $seo->analyze('<html></html>', ['title' => $longTitle]);
        $recommendations = $analysis->getRecommendations();
        
        $this->assertContains('title_too_long', array_column($recommendations, 'type'));
        
        // Test good title length
        $goodTitle = 'This is a good title length';
        $analysis = $seo->analyze('<html></html>', ['title' => $goodTitle]);
        $recommendations = $analysis->getRecommendations();
        
        $this->assertNotContains('title_too_long', array_column($recommendations, 'type'));
    }

    public function testDescriptionLength(): void
    {
        $seo = new SeoManager();
        
        // Test description too short
        $shortDesc = 'Short';
        $analysis = $seo->analyze('<html></html>', ['description' => $shortDesc]);
        $recommendations = $analysis->getRecommendations();
        
        $this->assertContains('description_too_short', array_column($recommendations, 'type'));
        
        // Test good description
        $goodDesc = 'This is a good description that provides useful information about the page content and is the right length for SEO.';
        $analysis = $seo->analyze('<html></html>', ['description' => $goodDesc]);
        $recommendations = $analysis->getRecommendations();
        
        $this->assertNotContains('description_too_short', array_column($recommendations, 'type'));
    }
}
```

## Performance Testing

### Load Testing

```php
class PerformanceTest extends TestCase
{
    public function testAnalysisPerformance(): void
    {
        $seo = new SeoManager();
        $content = $this->generateLargeContent();
        
        $startTime = microtime(true);
        $startMemory = memory_get_usage();
        
        $analysis = $seo->analyze($content);
        
        $executionTime = microtime(true) - $startTime;
        $memoryUsage = memory_get_usage() - $startMemory;
        
        // Assert performance constraints
        $this->assertLessThan(2.0, $executionTime, 'Analysis should complete within 2 seconds');
        $this->assertLessThan(50 * 1024 * 1024, $memoryUsage, 'Memory usage should be under 50MB');
    }

    public function testBatchProcessing(): void
    {
        $seo = new SeoManager();
        $contents = $this->generateMultipleContents(100);
        
        $startTime = microtime(true);
        
        foreach ($contents as $content) {
            $analysis = $seo->analyze($content);
        }
        
        $totalTime = microtime(true) - $startTime;
        $averageTime = $totalTime / count($contents);
        
        $this->assertLessThan(0.1, $averageTime, 'Average analysis time should be under 100ms');
    }

    private function generateLargeContent(): string
    {
        $content = '<html><head><title>Large Content Test</title></head><body>';
        
        for ($i = 0; $i < 1000; $i++) {
            $content .= "<p>This is paragraph {$i} with some content to analyze.</p>";
        }
        
        $content .= '</body></html>';
        return $content;
    }
}
```

## Test Data and Fixtures

### Creating Test Fixtures

```php
// tests/fixtures/SampleContent.php
class SampleContent
{
    public static function basicHtml(): string
    {
        return '
            <!DOCTYPE html>
            <html>
            <head>
                <title>Sample Page</title>
                <meta name="description" content="Sample description">
            </head>
            <body>
                <h1>Main Title</h1>
                <p>Sample content</p>
            </body>
            </html>
        ';
    }

    public static function articleHtml(): string
    {
        return '
            <article>
                <h1>Article Title</h1>
                <p>Article content with good SEO structure.</p>
                <img src="article-image.jpg" alt="Article Image">
            </article>
        ';
    }

    public static function productHtml(): string
    {
        return '
            <div class="product">
                <h1>Product Name</h1>
                <p>Product description</p>
                <span class="price">$29.99</span>
                <img src="product.jpg" alt="Product Image">
            </div>
        ';
    }
}
```

### Test Configuration Files

```php
// tests/config/test_config.php
return [
    'default_title' => 'Test Site',
    'default_description' => 'Test site description',
    'meta_tags' => [
        'author' => 'Test Author',
        'robots' => 'index,follow'
    ],
    'structured_data' => [
        'enabled' => true,
        'default_publisher' => [
            'name' => 'Test Publisher',
            'logo' => 'https://test.com/logo.jpg'
        ]
    ]
];
```

## Framework-Specific Testing

### Laravel Testing

```php
// Laravel Feature Test
class LaravelSeoTest extends TestCase
{
    use RefreshDatabase;

    public function testSeoServiceProvider(): void
    {
        $seoManager = app(SeoManager::class);
        $this->assertInstanceOf(SeoManager::class, $seoManager);
    }

    public function testSeoMiddleware(): void
    {
        $response = $this->get('/test-page');
        
        $response->assertStatus(200);
        $response->assertSee('<meta name="description"');
        $response->assertSee('<meta property="og:');
    }

    public function testBladeDirective(): void
    {
        $view = view('test-page', ['title' => 'Test Title']);
        $html = $view->render();
        
        $this->assertStringContainsString('<title>Test Title</title>', $html);
    }
}
```

### Symfony Testing

```php
// Symfony Functional Test
class SymfonySeoTest extends WebTestCase
{
    public function testSeoService(): void
    {
        $client = static::createClient();
        $container = $client->getContainer();
        
        $seoManager = $container->get(SeoManager::class);
        $this->assertInstanceOf(SeoManager::class, $seoManager);
    }

    public function testTwigExtension(): void
    {
        $client = static::createClient();
        $crawler = $client->request('GET', '/test-page');
        
        $this->assertResponseIsSuccessful();
        $this->assertSelectorExists('meta[name="description"]');
        $this->assertSelectorExists('meta[property="og:title"]');
    }
}
```

## Continuous Integration

### PHPUnit Configuration

```xml
<!-- phpunit.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="vendor/autoload.php"
         colors="true"
         processIsolation="false"
         stopOnFailure="false">
    <testsuites>
        <testsuite name="Unit">
            <directory suffix="Test.php">./tests/Unit</directory>
        </testsuite>
        <testsuite name="Integration">
            <directory suffix="Test.php">./tests/Integration</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory suffix="Test.php">./tests/Feature</directory>
        </testsuite>
    </testsuites>
    <coverage>
        <include>
            <directory suffix=".php">./src</directory>
        </include>
    </coverage>
</phpunit>
```

### GitHub Actions Workflow

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        php-version: [8.1, 8.2, 8.3]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: ${{ matrix.php-version }}
        extensions: dom, curl, libxml, mbstring, zip
        coverage: xdebug
    
    - name: Install dependencies
      run: composer install --prefer-dist --no-progress
    
    - name: Run tests
      run: vendor/bin/phpunit --coverage-clover coverage.xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
```

Testing ensures your SEO implementation is reliable, maintainable, and performs well across different scenarios and environments.