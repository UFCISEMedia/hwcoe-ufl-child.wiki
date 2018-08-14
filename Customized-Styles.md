Below are the customized CSS in the theme customizer:
/*Home Page Styles*/
.widget-post-thumbnail {
	width: 150px; 
	height:150px;
	float: left;
	margin-right: 20px;
}
/*Research Pages Styles*/
.shaded_block_text {
	background-color: #3E7198;
	color: #FFF; 
	margin-bottom: 20px;
	padding: 50px 40px 40px
}
.shaded_block_text h3 {
	margin-bottom: 15px;
}
.shaded_block_text h3 a {
	color: #a9dcda;
}
.shaded_block_text h3 a:hover {
	color: #fff;
}
.shaded_block_text p {
	margin-bottom: 15px;
}
.shaded_block_text p a {
	color: #a9dcda;
	font-weight: 100;
}
.shaded_block_text p a:hover {
	color: #fff;
	text-decoration: underline;
}
.shaded_block_text ol li {
	text-transform: none;
}
/*Graduate Academics Page*/
/*.entry-content p {
	clear: both;
}	*/
.df-image-cards-container {
}
.df-img-cards {
	width:32%;
	margin: 0 10px 20px 0;
	float: left;
}
.df-img-cards h2 {
	font-size: 20px;
}
.df-img-cards:nth-child(3) {
	margin-right: 0;
}
@media (max-width: 560px) {
	.df-img-cards {
		width:100%;
		margin: 0 0 20px 0;
		float: none;
	}
}
/*Graduate Ph.D. Page*/
.add-bullets li {
	list-style-type: square;
}
/*Faculty Page Styles*/
/*Removes post meata data*/
.post-template-single-post-faculty .widget-area, .post-template-single-post-faculty .entry-meta { 
	display:none;
}
.faculty_details h1 { 
	font-size: 30px; 
	margin: 50px 0 0;
	line-height: 43px;
}
.faculty_details h3 { 
	margin: 0;
}
.faculty_details h4 { 
	margin: 0;
	font-size: 22px;
}
.faculty_details ul li::before { 
	display: none;
}
.faculty_details ul li, .faculty_details ol li { 
	text-transform: none;
}
/*.category-faculty p {margin:0px;}*/
/*Faculty Contact Information Styles*/
.faculty_contact_information h3 { 
	margin-bottom: 10px;
}
.faculty_contact_information p {
	margin: 0px;
}
/*Table Styles*/
.tablepress thead th {
	background-color: #3E7198;
	color: #fff;
}
#tablepress-16 {
	background: #084b81;
}
#tablepress-16 h3 {
	color: #f37021;
	font-weight: 700;
	font-size: 84px;
	font-family: "gentona","Helvetica Neue",Helvetica,Arial,sans-serif;
	text-align: center;
	margin: 0;
	padding: 20px 15px 10px;
	text-shadow: 3px 3px 1px #fff;
}
#tablepress-16 td {
	color: #fef2d2;
	font-weight: 700;
	font-size: 16px;
	font-family: "gentona","Helvetica Neue",Helvetica,Arial,sans-serif;
	letter-spacing: 2px;
	text-transform: uppercase;
	text-align: center;
	line-height: 20px;
	border: none;
	padding: 7.5px 15px 20px;
}
#tablepress-16 td.column-1 {
	border-right: 4px solid #fef2d2;
}
#tablepress-16 tr.row-2 {
	border-bottom: 4px solid #fef2d2;
}
/*Newsletter Pages Styles*/
.wp-show-posts-entry-summary p {
	text-align: center;
}
.post-template-single-post-newsletter h3 {
	color: #bc581a;
	margin-bottom: 15px;
}
.newsletter_details h3 {
	margin-bottom: 0px
}
.nl-featured-story {
	width: 50%;
	float: left;
}
.nl-featured-story h3 {
	margin-bottom: 40px;
}
.nl-faculty-story img, .nl-events-story img, .nl-students-story img {
	float: left;
	padding-right: 20px;
}
.nl-faculty-story, .nl-events-story, .nl-students-story {
	clear: both;
	margin: 0 0 40px;
}
/*Events Page Styles*/
.events-table img {
	margin: 0 15px 20px 0;
}
/*#wpsp-1165 {background-color: #fff;}*/