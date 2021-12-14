# Progress Dialog In Kotlin
Just Create a [xml file](https://github.com/WackyCodes/AndroidUses/blob/main/kotlin-helper/combine/progessBar/layout_dialog_progress.xml) and [Class (kt file)](https://github.com/WackyCodes/AndroidUses/blob/main/kotlin-helper/combine/progessBar/ProgressView.kt) .

Now when you want to use just add below code in your activity or fragment.!
`   private var progressView: ProgressView ? = null 

    fun showDialog( ){
        if (progressView == null){
            progressView = ProgressView( this )
        }
        progressView?.show()
    }

    fun dismissDialog( ){
        progressView?.dismiss()
    }

`

Call `showDialog()` and `dismissDialog()` function to Show And Dissmiss Dialog!

