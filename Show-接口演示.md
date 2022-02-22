# 文件上传
```
    /**
     * MultipartFile类型的文件上传
     * @param file
     * @return 完成的文件信息
     */
    VirtualFile uploadFile(MultipartFile file);

    /**
     * File类型的文件上传
     * @param file
     * @return 完成的文件信息
     */
    VirtualFile uploadFile(File file);
    /**
     * InputStream类型的文件上传
     * @param is 文件流
     * @param fileName 文件名称
     * @return 完成的文件信息
     */
    VirtualFile uploadFile(InputStream is, String fileName);
   /**
     * MultipartFile类型的文件分片上传
     * @param file 文件
     * @return 完成的文件信息
     */
    VirtualFile multipartUpload(File file,MetaDataRequest metaDataRequest);
    /**
     * InputStream
     * @param inputStream 文件
     * @param metaDataRequest 文件名称
     * @return 完成的文件信息
     */
    VirtualFile multipartUpload(InputStream inputStream, MetaDataRequest metaDataRequest);
    /**
     * InputStream
     * @param file 文件
     * @param metaDataRequest 文件名称
     * @return 完成的文件信息
     */
    VirtualFile multipartUpload(MultipartFile file, MetaDataRequest metaDataRequest);
```
# 删除文件
```
    /**
     * 删除文件
     * @param fileName 文件名称
     * @return 是否删除
     */
    boolean removeFile(String fileName);
```
# 文件下载
```
    /**
     * 下载文件
     * @param fileName 文件名称
     * @param localFile 本地路径
     */
    void downloadFileToLocal(String fileName,  String localFile);

    /**
     * 下载文件
     * @param fileName 文件名称
     */
    InputStream downloadFileStream(String fileName);

    /**
     * 网络文件转存
     * @param fileUrl 文件地址
     * @param referer 鉴权信息
     * @param fileName 文件名称
     * @return
     */
    VirtualFile saveToCloudStorage(String fileUrl, String referer,String fileName);
```
# 文件移动
```    
    /**
     * InputStream
     * @param inputStream 文件
     * @param fileName 文件名称
     * @return 断点续传
     */
     VirtualFile resumeUpload(InputStream inputStream,String fileName);
    /**
     * InputStream
     * @param metaDataRequest 文件
     * @param request 文件名称
     * @return 断点续传
     */
    abstract CheckFileResult checkFile(MetaDataRequest metaDataRequest, HttpServletRequest request);
```
# 文件列表 
```  
 /**
     * InputStream
     * @param metaDataRequest 文件
     * @param request 文件名称
     * @return 断点续传
     */
    abstract List<VirtualFile> fileList(FileListRequesr fileListRequesr);
```
# 判断文件是否存在
```
    boolean exists(String fileName);
```