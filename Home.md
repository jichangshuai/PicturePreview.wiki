Welcome to the PicturePreview wiki!

# Usage

## Step 1. Add the JitPack repository to your build file

`allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}`

## Step 2. Add the dependency

`dependencies {
	        implementation 'com.github.jichangshuai:PicturePreview:0.9.6-beta.1'
	}`

## Step 3. init and setup data source

`private static String[] source = new String[]{};`
`private PicturePreview picturePreview;`
`...`
`picturePreview = findViewById(R.id.picture_preview);`
`picturePreview.setDataSource(Arrays.asList(source));`